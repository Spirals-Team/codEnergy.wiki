## Overview

`codEnergy` is composed of 2 docker images.

---
The first image (`spirals/powerapi-code-energy-analysis`) wraps `PowerAPI`.
It embeds an `UnixSocket` server that listens connexion of an `Agent`.
Once connected, the `Agent` sent critical runtime informations (metrics, call-stack, ...) to the server.
The server converts then these informations into power reports.

---

The second image (`spirals/powerapi-agent`) connects to an external target application, tracks its activities and sends data to the server.
Several agents can be run at the same time.

---

NB1: Our approach is currently limited to C-family programs.
We plan to extend the approach soon.

NB2: Our approach is experimental and can contain bugs.


## Prerequisites

### `InfluxDB`

Use the official docker image ([LINK](https://store.docker.com/images/2053499a-fe59-495d-a024-518311223f3f)), start the server and create a database (`codenergy`).

---

### `codEnergy`

For testing purpose, clone the repository and edit the settings (`_config.yml`) with your own `InfluxDB` settings.
Once done, build the site in local with `jekyll serve` and check the [address](http://127.0.0.1:4000/codEnergy).

Two pages are available: `/codEnergy/charts` for getting software energy distribution over methods and `/codEnergy/compare` for comparing the energy distribution between two programs.

If you want to add feature or fix bug, fork this project, follow the same steps and send a PR.

---

### `spirals/powerapi-code-energy-analysis`
First, you will need to configure correctly `PowerAPI`.
The best way is to create a volume container that will persist data on disk.

* Create the container:

```
docker create -v /conf --name powerapi-conf alpine /bin/true 2>/dev/null
```

* Download the default `conf` ([LINK](https://github.com/Spirals-Team/powerapi/tree/master/powerapi-cli/src/universal/conf)) and edit `powerapi.conf` with your own settings. An example is described below:

```
# To be edited

powerapi.cpu.topology = [
  { core = 0, indexes = [0, 16] }
  { core = 1, indexes = [2, 18] }
  { core = 2, indexes = [4, 20] }
  { core = 3, indexes = [6, 22] }
  { core = 4, indexes = [8, 24] }
  { core = 5, indexes = [10, 26] }
  { core = 6, indexes = [12, 28] }
  { core = 7, indexes = [14, 30] }
  { core = 8, indexes = [1, 17] }
  { core = 9, indexes = [3, 19] }
  { core = 10, indexes = [5, 21] }
  { core = 11, indexes = [7, 23] }
  { core = 12, indexes = [9, 25] }
  { core = 13, indexes = [11, 27] }
  { core = 14, indexes = [13, 29] }
  { core = 15, indexes = [15, 31] }
]

powerapi.sampling.interval = 250ms
powerapi.libpfm.events = [ "CPU_CLK_UNHALTED:THREAD_P", "CPU_CLK_UNHALTED:REF_P" ]
powerapi.libpfm.formulae.cycles-thread = "CPU_CLK_UNHALTED:THREAD_P"
powerapi.libpfm.formulae.cycles-ref = "CPU_CLK_UNHALTED:REF_P"

powerapi.libpfm.formulae.cycles = [
  { coefficient = 12.0, formula = [90.36287358589925,4.384989169777572E-9,-3.555371262619652E-18] }
  { coefficient = 13.0, formula = [88.33334667840285,1.0158931418772791E-8,-7.590223373382766E-18] }
  { coefficient = 14.0, formula = [88.48957690238973,1.403228913655687E-8,-1.3003743074288107E-17] }
  { coefficient = 15.0, formula = [89.1552093891213,1.0948537978196809E-8,-8.03759693633134E-18] }
  { coefficient = 16.0, formula = [89.07792661838221,1.5022098873859935E-8,-1.1349848414497363E-17] }
  { coefficient = 17.0, formula = [91.33881727895943,1.0821679050024008E-8,-5.990410344566407E-18] }
  { coefficient = 18.0, formula = [89.77415462500886,1.661722638928956E-8,-9.819318400626279E-18] }
  { coefficient = 19.0, formula = [90.48630613134941,1.7055867430112648E-8,-9.5555375264025E-18] }
  { coefficient = 20.0, formula = [90.5811861279069,2.1681117082914515E-8,-1.2899081547355044E-17] }
  { coefficient = 21.0, formula = [90.24015150187,2.3271569081677213E-8,-1.2674911672603407E-17] }
  { coefficient = 22.0, formula = [91.16153150084062,2.30116109412569E-8,-1.2551003764491171E-17] }
  { coefficient = 23.0, formula = [90.99555203322046,2.3557503295654073E-8,-1.198624346890964E-17] }
  { coefficient = 24.0, formula = [90.13446101500023,2.8942259309090298E-8,-1.3521308753550497E-17] }
]

powerapi.disk.interval = 1s
powerapi.disk.formulae = [
  { name = "sda",
    models = {
      read = [
        { condition = "<= 262258688", coeffs = [ 0.00, 2.57815936e-08 ] }
        { condition = "> 262258688", coeffs = [ 6.90833130, 4.05791666e-10 ] }
      ],
      write = [
        { condition = "<= 858030080", coeffs = [ 0.00, 1.17512946e-08 ] }
        { condition = "> 858030080", coeffs = [ 9.75401747, 4.11850301e-10 ] }
      ]
    }
  }
]

powerapi.influx.host = "localhost"
powerapi.influx.port = 8086
powerapi.influx.username = "root"
powerapi.influx.pwd = "root"
powerapi.influx.database = "codenergy"

# Default

powerapi.actors.timeout = 10s
```

* Copy all files from the `conf` folder inside the container:

```
#1: docker run --rm -it --name=pconf --volumes-from powerapi-conf alpine /bin/sh
#2: docker cp conf/* $(docker ps -f name=pconf -q):/conf
```

* You can use the image as follows:

```
docker run \
  --rm \
  -it \
  --privileged \
  --pid=host \
  -v /tmp:/tmp \
  -v /sys:/sys \
  --volumes-from powerapi-conf \
  spirals/powerapi-code-energy-analysis
```

---

### `spirals/powerapi-agent`

* Download the docker image:

```
docker pull spirals/powerapi-agent
```

* You can use the image as follows:

```
docker run \
  --rm \
  --privileged \
  --pid=host \
  -v /tmp:/tmp \
  -v $ABS_PATH/$APP_FOLDER:/apps/$APP_FOLDER \
  spirals/powerapi-agent \
  $THRESHOLD \
  $TAG \
  $CMD_TO_SEARCH \
  $CMD
```

where `$APP_FOLDER` corresponds to the folder name of the application,
`$THRESHOLD` to the limit to trigger the interruption,
`$TAG` to the tag name used in `InfluxDB`,
`$CMD_TO_SEARCH` to the command name to retrieve the PIDs,
`$CMD` the command to use with all required paremeters.

## Case-study: source-code energy monitoring of a `redis` instance

* Clone the version 3.2 of `redis`:

```
git clone https://github.com/antirez/redis.git
```

* Compile:

```
make
```

* Edit the configuration:

```
vim redis.conf
```

* Start the server `spirals/powerapi-code-energy-analysis`:

```
docker run \
  --rm \
  -it \
  --privileged \
  --pid=host \
  -v /tmp:/tmp \
  -v /sys:/sys \
  --volumes-from powerapi-conf \
  spirals/powerapi-code-energy-analysis
```

* Start the agent and the application to monitor:

```
docker run \
  --rm \
  --privileged \
  --pid=host \
  -v /tmp:/tmp \
  -v /home/colmant/code/redis:/apps/redis \
  spirals/powerapi-agent \
  1000000000 \
  redis \
  redis-server \
  /apps/redis/src/redis-server \
  /apps/redis/redis.conf
```

* Wait until the server is ready (check output).

* Stress the `redis` instance as follows:

```
redis/src/redis-benchmark \
  -d 512 \
  -P 100000 \
  -t ping,mset,get,incr,lpush,lpop,sadd,spop,lpush,lrange_100
```

* Check the data in `InfluxDB` and in the `codEnergy` website.
