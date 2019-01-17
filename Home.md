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

### Add port 9091 to firewall rule.

Add the following line into `/etc/sysconfig/iptables`, then run `$ service iptables restart` to make iptables changes effective.

```Bash
-A INPUT -p tcp -m state --state NEW -m tcp --dport 9091 -j ACCEPT
```
