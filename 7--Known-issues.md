# Known issues
* **SCREEN function deprecated** Due to a large principal code update from Zabbix v5.4.0 onwards the SCREENS functionality in mailGraph no longer functions correctly. SCREENS have moved to DASHBOARDS. Code is underway to allow mailGraph to pick up items from a Dashboard similar as it has worked before with a Screen. As a Dashboard is now a composite of many types of elements some more extensive coding and testing is required to make this work properly again.
** (2024/12/30) I've not found a way yet to provide a new or similar way to get DASHBOARD functionality in place - considering to abondon this idea and to focus on Zabbix 7 compatibility

# Details
Details and/or other issues can be found in the [[ "Issues" | https://github.com/moudsen/mailGraph/issues ]]  register.