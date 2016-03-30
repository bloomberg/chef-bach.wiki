# Chef-Bach cluster monitoring components

***

Chef-Bach includes components to monitor server parameters like CPU, memory, network etc and parameters exposed by Java processes exposed through their JMX mbeans. The following diagram details how all the monitoring and alarming components work together in Chef-Bach.
![](https://github.com/bloomberg/chef-bach/blob/pages/wiki-images/chef-bach-monitoring.jpg)  

**Diamond** - used to collect stats on server parameters

**JMXTrans** - used to collect stats from JMX mbeans exposed by Java processes

**Graphite** - used to store data collected from servers and java processes

**Zabbix** - used for alarming

Even though ``Zabbix`` agents can collect data from individual nodes, we don't use them to populate data into the ``Zabbix`` database. Instead we use data already stored in ``Graphite`` to populate ``Zabbix`` and generate alarms using ``Zabbix`` triggers. We query ``Graphite`` database and use ``Zabbix Sender`` to send the data to ``Zabbix``.   