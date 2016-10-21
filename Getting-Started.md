### Cluster Setup
#### Hadoop
`Hadoop` is deployed on `10018` ~ `10024` and `10026`, resides in `/opt/` directory, and the version is `2.6.3`.

#### Hive
`Hive` is currently deployed on `10014`, located in `/usr/` directory, and the version is `2.1.0`.

#### Presto
`Presto` cluster includes `10014`, `10015`, `10017`, `10025`, `10027` ~ `10030`, and currently used version is `0.147`. `Presto` resides in `/home/cym/` directory.

#### Kafka
`Kafka` cluster consists of `10011` ~ `10013`, and is located in `/opt` directory. Current used version is `0.9.0.1`.

#### Meta Server
`Meta Server` is placed on `10011`, and is under `/opt/` directory. Currently using `Postgres v9.5.3`.

### Deployment
Download [releases](https://github.com/dbiir/RealTimeAnalysis/releases), and unzip. Copy the folder to destined cluster, and specify hostname of machines running `Loader` in `loaders` file, then run `./sbin/deploy.sh`, which will distribute needed files to all loader machines.

### Running
1. Running Loader
[Edit config file](Configuration). Run `./sbin/start-loaders.sh`, and all loaders will start in background. Check `running` file will see running logs.
2. Running LoaderClient
[Edit config file](Configuration). Run `./sbin/loaderClient-daemon.sh $basefile $topic $speed $recordlen $sf`.