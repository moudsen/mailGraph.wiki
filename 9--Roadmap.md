| Version | Enhancements |
| :---: | :--- |
| v1.23 | Passing and using proxy settings in mailGraph.php. |
| v1.30 | Removing the "Graph get" function into a standalone PHP script. This will a) disassociate the function from the main code and b) prepare for upcoming enhancements in Zabbix where the graph image can actually be retreived via the Zabbix API instead of this "(non-supported) workaround" (as per Zabbix developers in https://support.zabbix.com/browse/ZBXNEXT-562 and https://support.zabbix.com/browse/ZBXNEXT-5611). Additional benefit is that fetching images for other webhooks will become relatively 'easy'. |

# Ideas
Always welcome! Brainfarts from my end:
| Enhancement |
| :--- |
| Ability to switch templates via Tags in a Trigger. |