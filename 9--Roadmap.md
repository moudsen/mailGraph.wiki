| Version | Enhancements |
| :---: | :---: |
| v2.xx | (Semi)Automatic updates of mailGraph (starting with code but at a later moment also for Zabbix related code via the Zabbix API). |
| v2.2x | Automatic setup and installation. |
| v2.1x | **DONE** Refactoring for deprecated or removed functions in Zabbix specifically targeting Zabbix 6.4. |
| v2.xx | Removing the "Graph get" function into a standalone PHP script. This will a) disassociate the function from the main code and b) prepare for | v1.3x | Adding images auto-clean/delete, Log retention and several easy TWIG macro references to certain Zabbix areas |

# Pending with Zabbix

**_Since 2019_**

Upcoming enhancements in Zabbix where the graph image can actually be retrieved via the Zabbix API instead of this "(non-supported) workaround" (as per Zabbix developers in https://support.zabbix.com/browse/ZBXNEXT-562 and https://support.zabbix.com/browse/ZBXNEXT-5611). Additional benefit is that fetching images for other webhooks will become relatively 'easy' to consume. Meanwhile considering splitting the "Graph get" function into standalone unit within mailGraph for the purpose of easy re-usage.

# Ideas
Always welcome! Brainfarts from my end:
| Enhancement |
| :---: |
| Ability to switch templates via custom Tags in a Trigger. |
| Ability to attach a dashboard output to the message. |