# The id of the broker. This must be set to a unique integer for each broker.
broker.id=1

# Switch to enable topic deletion or not, default value is false
delete.topic.enable=true

# Replication configurations
num.replica.fetchers=2
replica.fetch.max.bytes=10485760
replica.fetch.wait.max.ms=500
replica.high.watermark.checkpoint.interval.ms=5000
replica.socket.timeout.ms=30000
replica.socket.receive.buffer.bytes=10485760
replica.lag.time.max.ms=30000
min.insync.replicas=1
replica.fetch.min.bytes=1

controller.socket.timeout.ms=30000
controller.message.queue.size=100

# Log configuration
background.threads=10
num.partitions=8
message.max.bytes=10485760
auto.create.topics.enable=false

log.index.interval.bytes=10485760
log.index.size.max.bytes=204857600
log.retention.hours=48
log.flush.interval.ms=30000
log.flush.interval.messages=100000
log.flush.scheduler.interval.ms=10000
log.flush.offset.checkpoint.interval.ms=60000
log.roll.hours=48
log.retention.check.interval.ms=600000
log.segment.bytes=1073741824
log.segment.delete.delay.ms=60000

# Socket server configuration
num.io.threads=16
num.network.threads=16
socket.request.max.bytes=10485760
socket.receive.buffer.bytes=10485760
socket.send.buffer.bytes=10485760
queued.max.requests=5000
fetch.purgatory.purge.interval.requests=3000
producer.purgatory.purge.interval.requests=3000
connections.max.idle.ms=600000
controlled.shutdown.enable=false

#default 
compression.type=gzip
auto.leader.rebalance.enable=true
leader.imbalance.check.interval.seconds=300
leader.imbalance.per.broker.percentage=10
log.retention.bytes=-1
max.connections.per.ip=20000 
replica.fetch.backoff.ms=3000
request.timeout.ms=30000
unclean.leader.election.enable=true
default.replication.factor=2
log.cleaner.backoff.ms=15000

#consumer
fetch.min.bytes=1
fetch.message.max.bytes=10485760

offset.metadata.max.bytes=40960
offsets.commit.required.acks=-1
offsets.commit.timeout.ms=5000
offsets.load.buffer.size=10242880
offsets.retention.minutes=14400
offsets.retention.check.interval.ms=600000
offsets.topic.compression.codec=0
offsets.topic.num.partitions=40
offsets.topic.replication.factor=2
offsets.topic.segment.bytes=104857600

group.max.session.timeout.ms=300000
group.min.session.timeout.ms=6000

############################# Socket Server Settings #############################

# The address the socket server listens on. It will get the value returned from 
# java.net.InetAddress.getCanonicalHostName() if not configured.
#   FORMAT:
#     listeners = listener_name://host_name:port
#   EXAMPLE:
#     listeners = PLAINTEXT://your.host.name:9092
listeners=PLAINTEXT://127.0.0.1:9092

# Hostname and port the broker will advertise to producers and consumers. If not set, 
# it uses the value for "listeners" if configured.  Otherwise, it will use the value
# returned from java.net.InetAddress.getCanonicalHostName().
advertised.listeners=PLAINTEXT://127.0.0.1:9092

# Maps listener names to security protocols, the default is for them to be the same. See the config documentation for more details
#listener.security.protocol.map=PLAINTEXT:PLAINTEXT,SSL:SSL,SASL_PLAINTEXT:SASL_PLAINTEXT,SASL_SSL:SASL_SSL



############################# Log Basics #############################

# A comma seperated list of directories under which to store log files
log.dirs=/data5/kafka-logs,/data6/kafka-logs,/data7/kafka-logs,/data8/kafka-logs,/data9/kafka-logs


# The number of threads per data directory to be used for log recovery at startup and flushing at shutdown.
# This value is recommended to be increased for installations with data dirs located in RAID array.
num.recovery.threads.per.data.dir=4



############################# Zookeeper #############################

# Zookeeper connection string (see zookeeper docs for details).
# This is a comma separated host:port pairs, each corresponding to a zk
# server. e.g. "127.0.0.1:3000,127.0.0.1:3001,127.0.0.1:3002".
# You can also append an optional chroot string to the urls to specify the
# root directory for all kafka znodes.
zookeeper.connect=127.0.0.1:2181,127.0.0.1:2182,127.0.0.1:2183/kafka

# Timeout in ms for connecting to zookeeper
zookeeper.connection.timeout.ms=6000
zookeeper.session.timeout.ms=2000
zookeeper.sync.time.ms=2000
