## Zabbix caching
Please consider using the PERIOD/PERIODS settings wisely as Zabbix will place requested values into it's Cache, likely resulting in "Zabbix value cache working in low memory mode" issues!

Increment the `ValueCacheSize` setting in your 'zabbix_server.conf` is this happens (suggest to double the default value until the issue resolves as there is no way to predict the exact value of this setting).