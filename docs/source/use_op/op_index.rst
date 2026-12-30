索引操作
=================

http://${VEARCH_URL}代表vearch服务, $db_name是创建的库名, $space_name是创建的表空间名, $index_name是表空间中的索引名

索引重建
----------------

重要说明
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

索引重建是一个非常重的操作, 会直接影响线上服务, 执行前务必了解以下几点:

1. 资源消耗大: 索引训练与构建会占用大量 CPU 和内存, 重建期间节点的 CPU、内存水位会明显升高。

2. 耗时长: 单个分片的重建通常需要小时级别(与数据量、维度、索引类型有关), 加上串行调度, 整体重建周期可能长达数小时甚至数天。

3. 副本摘流: 分片副本在重建期间会被标记为"重建中", 上层查询会绕开该副本, 不由它提供服务; 该副本重建完成后再恢复, 接着滚动到下一个副本。即同一时刻每个分片最多只有一个副本处于重建中, 其余副本继续对外服务, 但分片的读能力会有所下降。分片的 leader 副本会被安排到最后一个重建, 重建 leader 前 master 会先把 leader 迁移到其它健康的follower 上, 因此多副本分片的 leader 读基本不受影响; 单副本分片无法迁移 leader, 重建期间该分片的 leader 读会直接报错(PARTITION_LEADER_REBUILDING)。

4. 全局串行: 整个集群同一时刻只会有一个重建任务在执行, 前一个任务完成后才会调度下一个; 同一个表空间同一时间也只能有一个进行中的重建任务。

综上, 索引重建会消耗节点资源、降低分片读能力并占用较长时间, 只建议在业务低流量时段执行。

背景
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

向量索引(如IVFRABITQ、IVFPQ、HNSW等)多是为近似检索设计的, 本身就存在一定的漏召。随着数据的插入、更新和删除, 索引可能发生倾斜甚至漂移, 进一步加剧漏召、降低召回率:

1. IVFRABITQ、IVFPQ 这类基于聚类的索引, 在构建前需要训练得到聚类参数; 数据分布变化后, 之前训练的参数无法拟合当前数据分布, 导致索引倾斜。

2. HNSW 这类图索引, 删除操作为了保持连通性和可控的更新复杂度, 采用标记删除而非真正删除, 导致图结构倾斜。

因此需要一种重建索引的机制来修复索引倾斜问题, 提升召回率。Vearch 提供了 ``/index/rebuild`` 系列接口, 支持按 集群/库/表空间/索引 四种粒度触发重建, 并支持查看进度与取消。

索引重建由 master 统一调度, 以分片副本为单位下发到 partition server 执行; 多副本分片只训练/构建一次, 其余副本直接复用结果以降低开销。重建过程中的副本不参与查询, 重建完成后自动恢复。

触发重建
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

重建表空间下全部向量索引
""""""""""""""""""""""""""""""""

::

  curl -XPOST http://${VEARCH_URL}/index/rebuild/dbs/$db_name/spaces/$space_name \
  --data '{
      "drop_before_rebuild": true
  }'

重建指定索引
""""""""""""""""""""""""""""""""

::

  curl -XPOST http://${VEARCH_URL}/index/rebuild/dbs/$db_name/spaces/$space_name/indexes/$index_name

重建指定分片
""""""""""""""""""""""""""""""""

::

  curl -XPOST http://${VEARCH_URL}/index/rebuild/dbs/$db_name/spaces/$space_name \
  --data '{
      "partition_id": 1
  }'

重建整个库下所有表空间
""""""""""""""""""""""""""""""""

::

  curl -XPOST http://${VEARCH_URL}/index/rebuild/dbs/$db_name

重建整个集群所有表空间
""""""""""""""""""""""""""""""""

::

  curl -XPOST http://${VEARCH_URL}/index/rebuild

请求体参数说明(均为可选):

index_name: 要重建的索引名, 指定时需要同时指定库名和表空间名(也可以直接写在路径中)。不指定时重建该表空间下全部向量索引, 多个索引会按顺序逐个重建, 前一个完成后才开始下一个。

partition_id: 只重建指定分片, 不指定或为 0 时重建该表空间的全部分片。指定时需要同时指定库名和表空间名。

drop_before_rebuild: 是否在重建前先删除旧索引, 默认 false。重建期间无论该参数取值如何, 该副本都会被标记为"重建中", 上层查询会绕开该副本、不由它提供服务。默认 false 时新旧索引在内存中并存, 重建过程中的内存占用会明显升高(峰值接近翻倍), 内存紧张时有 OOM 风险; 设置为 true 时先删除旧索引再重建, 内存占用更低, 且由于重建期间该副本本来就不对外服务, 删除旧索引对查询没有额外影响。建议设置为 true。

describe: 训练方式参数, 透传给引擎, 默认 0。

max_retries: 单个任务失败后的最大重试次数, 不指定或小于等于 0 时默认为 3。

返回示例:

::

  {
    "code": 0,
    "msg": "success",
    "data": {
        "space_key": "$db_name/$space_name",
        "indexes": ["feature"],
        "current_index": 0,
        "current_target": "feature",
        "total_tasks": 3,
        "completed_tasks": 0,
        "failed_tasks": 0,
        "running_tasks": 0,
        "pending_tasks": 3,
        "success_ratio": 0,
        "overall_percent": 0,
        "status": "pending",
        "max_retries": 3
    }
  }

说明:

1. 同一个表空间同一时间只能有一个进行中的重建任务; 若已有状态为 pending 或 running 的任务, 再次触发会返回 "already running/pending" 的错误。上一次任务已经结束(completed/failed/cancelled)时, 再次触发会覆盖之前的记录。

2. 库或表空间不存在、表空间被 disabled、分片不健康(副本不足或无 leader)时, 触发会失败。

3. 按库或集群粒度触发时, 会逐个表空间执行, 单个表空间的失败不影响其它表空间, 返回结果中会包含每个表空间的状态与错误信息。

查看重建进度
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

查看指定表空间的重建进度(含每个分片副本的任务详情)
""""""""""""""""""""""""""""""""

::

  curl -XGET http://${VEARCH_URL}/index/rebuild/dbs/$db_name/spaces/$space_name/progress

查看指定库下所有表空间的重建进度汇总
""""""""""""""""""""""""""""""""

::

  curl -XGET http://${VEARCH_URL}/index/rebuild/dbs/$db_name/progress

查看整个集群所有表空间的重建进度汇总
""""""""""""""""""""""""""""""""

::

  curl -XGET http://${VEARCH_URL}/index/rebuild/progress

返回字段说明:

space_key: 表空间标识, 格式为 "$db_name/$space_name"。

indexes: 本次重建涉及的全部索引名; current_index 与 current_target 表示当前正在重建的是第几个索引及其名称。当表空间有多个向量索引时, 会按顺序逐个重建。

total_tasks: 任务总数, 等于参与重建的分片数 x 副本数。

completed_tasks / failed_tasks / running_tasks / pending_tasks: 各状态的任务数, 其中 pending 表示已规划但尚未下发到 partition server。

success_ratio: 成功率, 取值 0.0 ~ 1.0。

overall_percent: 总体进度百分比, 0 ~ 100。

status: 整体状态, 取值见下文"状态说明"。

error_msg: 整体失败原因。

enqueued_at / started_at / finished_at: 任务入队、开始与结束时间。

retry_count / max_retries: 当前重试次数与最大重试次数。

tasks: 每个分片副本的任务列表, 包含 partition_id、node_id、replica_index、status、progress、error_message、start_time、complete_time、is_trainer(是否为训练副本)等字段。

库级别与集群级别的汇总接口返回 results 数组(每个表空间一条进度记录)以及 total、completed_count、failed_count、cancelled_count、running_count、pending_count 等计数。

取消重建
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

取消指定表空间的重建
""""""""""""""""""""""""""""""""

::

  curl -XPOST http://${VEARCH_URL}/index/rebuild/dbs/$db_name/spaces/$space_name/cancel

取消指定库下所有表空间的重建
""""""""""""""""""""""""""""""""

::

  curl -XPOST http://${VEARCH_URL}/index/rebuild/dbs/$db_name/cancel

取消整个集群所有表空间的重建
""""""""""""""""""""""""""""""""

::

  curl -XPOST http://${VEARCH_URL}/index/rebuild/cancel

返回示例:

::

  {
    "code": 0,
    "msg": "success",
    "data": {
        "db_name": "$db_name",
        "space_name": "$space_name",
        "cancelled": true,
        "reason": "pending record cancelled",
        "status": "cancelled"
    }
  }

返回字段说明:

cancelled: 本次调用是否真正把任务置为 cancelled。

cancelled_tasks: 被取消的尚未下发的任务数(仅 running 状态下有值)。

reason: 取消结果说明。

status: 任务当前状态。

注意:

1. 任务处于 pending(尚未下发任何任务)时, 取消会把整个任务置为 cancelled。

2. 任务处于 running 时, 取消只会停止下发尚未开始的分片任务, 已经下发到 partition server 的任务会继续执行直到完成; 任务状态会在全部在途任务结束后收敛为 cancelled, 且不会再开始下一个索引的重建。

3. 任务已经处于 completed 或 failed 时无法取消, 返回中会说明原因。

4. 表空间没有重建记录时返回错误码 REBUILD_RECORD_NOT_EXIST。

状态说明
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
任务整体状态(status)取值:

pending: 已入队, 等待调度下发。

running: 至少有一个分片任务已下发并在执行中。

completed: 全部分片任务执行成功, 为终态。

failed: 存在失败的分片任务且重试次数已用尽, 为终态。

cancelled: 任务被取消且在途任务已全部结束, 为终态。

单个分片任务的状态只会是 running、completed 或 failed。

此外, 分片副本在重建期间会被标记为"索引重建中"(不参与查询), 若重建失败会被标记为"重建失败"(同样不参与查询, 直到后续一次重建成功才恢复), 可通过 ``/$db_name/$space_name`` 与 ``/partitions`` 接口查看副本状态。

注意事项
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. 索引训练与构建会消耗大量 CPU 和内存, 且耗时通常为小时级别(与数据量、维度、索引类型有关), 建议在业务低峰期执行。

2. 多副本分片只会训练/构建一次, 其余副本复用结果; 调度上全局严格串行, 同一时刻整个集群只有一个分片副本任务在执行, 多个分片、多个副本之间都是逐个滚动进行的。

3. 目前仅支持重建单字段的向量索引(IVFRABITQ、IVFPQ、HNSW、IVFFLAT 等), 复合索引(标量索引)不在重建范围内。

4. 建议根据业务的数据更新频率定期重建索引, 以修复索引倾斜、维持召回率; 管控侧可以基于本接口创建定时重建任务。