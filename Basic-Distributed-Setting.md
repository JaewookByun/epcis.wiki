### Basic Distributed Setting
> It is a minimal distributed setting for MongoDB.

> Also, it is just for reference,
> since each user or developer may have one's event management strategy.
> (e.g. indexing on timestamp or sharding-key on Mongo object id)

### Prepare a sharding
> Make a directory for logging as [l]

> Make three directories for three mongo daemons as [d1] [d2] [d3]

> Make a directory for configuration server as [c]

### Run distributed MongoDB
> [Mongo/Bin]> ./mongod --fork --logpath [l]/mongodb1.log --shardsvr --dbpath [d1] --port 10000

> [Mongo/Bin]> ./mongod --fork --logpath [l]/mongodb2.log --shardsvr --dbpath [d2] --port 20000

> [Mongo/Bin]> ./mongod --fork --logpath [l]/mongodb3.log --shardsvr --dbpath [d3] --port 10000

> [Mongo/Bin]> ./mongod --fork --logpath [l]/mongodbc.log --configsvr --dbpath [c] --port 40000

> [Mongo/Bin]> ./mongos --fork --logpath [l]/mongodbs.log --configdb localhost:40000 --chunkSize 1

> then, you successfully run Mongo Server, you can access Mongo console as follows

> [Mongo/Bin]> ./mongo

### Set up Sharding in Mongo console
> [MongoConsole]> use admin

> // Add 3 Shards

> [MongoConsole]> db.runCommand({addshard:'localhost:10000'});

> [MongoConsole]> db.runCommand({addshard:'localhost:20000'});

> [MongoConsole]> db.runCommand({addshard:'localhost:30000'});

> // Make 'epcis' database become sharding-enabled

> [MongoConsole]> db.runCommand({enablesharding:'epcis'});

> // Make each collection in 'epcis' database become shard-ed-collection

> // In this script, I use sharding-key as Mongo object id

> [MongoConsole]> db.runCommand({shardcollection:'epcis.AggregationEvent', key:{_id:1}});

> [MongoConsole]> db.runCommand({shardcollection:'epcis.ObjectEvent', key:{_id:1}});

> [MongoConsole]> db.runCommand({shardcollection:'epcis.QuantityEvent', key:{_id:1}});

> [MongoConsole]> db.runCommand({shardcollection:'epcis.TransactionEvent', key:{_id:1}});

> [MongoConsole]> db.runCommand({shardcollection:'epcis.TransformationEvent', key:{_id:1}});