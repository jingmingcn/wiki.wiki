## Install Prometheus Pushgateway on Centos 6.9

### Download and Install Pushgateway

Prometheus Pushgateway releases page is: [https://github.com/prometheus/pushgateway/releases](https://github.com/prometheus/pushgateway/releases).

Install the `pushgateway` executable file into `/usr/bin/` folder. The folder path is used in the initd service file.
 
```Bash
$ cd /tmp/
$ wget https://github.com/prometheus/pushgateway/releases/download/v0.7.0/pushgateway-0.7.0.linux-amd64.tar.gz
$ tar -xvf pushgateway-0.7.0.linux-amd64.tar.gz
$ cp pushgateway-0.7.0.linux-amd64/pushgateway /usr/bin/pushgateway
```
### create init.d service file and add pushgateway as service.

The file could be found here([https://github.com/jingmingcn/wiki/blob/master/prometheus-rpm/pushgateway/contrib/pushgateway.init](https://github.com/jingmingcn/wiki/blob/master/prometheus-rpm/pushgateway/contrib/pushgateway.init)). 

Save the init.d service file into `/etc/init.d/` folder.

```Bash
$ cp pushgateway.init /etc/init.d/pushgateway
$ chmod u+x /etc/init.d/pushgateway
$ chkconfig --add pushgateway
$ chkconfig pushgateway on
```
The pushgateway service file depends on `daemonize` command. To install the `daemonize` tool, see [daemonize installation instruction](http://software.clapper.org/daemonize/#installation). According to the path defined in `/etc/init.d/functions`, the `daemonize` tool should be installed into one of the following folder,  `/sbin`, `/usr/sbin`, `/bin` or `/usr/bin`, instead of the default `/usr/local/sbin/` folder, or the pushgateway service script cannot find the `daemonize` command.

### Add port 9091 to the firewall rule.

Add the following line into `/etc/sysconfig/iptables`, then run `$ service iptables restart` to make iptables changes effectively.

```Bash
-A INPUT -p tcp -m state --state NEW -m tcp --dport 9091 -j ACCEPT
```
### Run `pushgateway` service

To run the pushgateway service, use the command below.
```Bash
$ service pushgateway start
```
Then the service could be access by http://localhost:9091, replace localhost with your host's ip address.

### Config pushgateway into Prometheus

Add the following script into `/etc/prometheus/prometheus.yml`, inner the `scrape_configs` item.

```YAML
  - job_name: 'pushgateway'
    honor_labels: true
    static_configs:
    - targets:
      - 'localhost:9091'
```
Restart Prometheus. `$ service prometheus restart`

### Use pushgateway to collect metrics.

#### The command line way

Push something more complex into the group identified by {job="some_job",instance="some_instance"}.

```Bash
cat <<EOF | curl --data-binary @- http://localhost:9091/metrics/job/some_job/instance/some_instance
# TYPE some_metric counter
some_metric{label="val1"} 42
# TYPE another_metric gauge
# HELP another_metric Just an example.
another_metric 2398.283
EOF
```
Reference: [https://github.com/prometheus/pushgateway](https://github.com/prometheus/pushgateway)

#### The python way

See [Client Python](https://github.com/prometheus/client_python#exporting-to-a-pushgateway)

```Python
from prometheus_client import CollectorRegistry, Gauge, push_to_gateway

registry = CollectorRegistry()
g = Gauge('job_last_success_unixtime', 'Last time a batch job successfully finished', registry=registry)
g.set_to_current_time()
push_to_gateway('localhost:9091', job='batchA', registry=registry)
```


