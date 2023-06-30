| Version | Enhancements |
| :---: | :---: |
| v1.2x | Bug fixes and minor enhancements |
| v1.3x | Adding images auto-clean/delete, Log retention and several easy TWIG macro references to certain Zabbix areas |
| v2.xx | Removing the "Graph get" function into a standalone PHP script. This will a) disassociate the function from the main code and b) prepare for upcoming enhancements in Zabbix where the graph image can actually be retreived via the Zabbix API instead of this "(non-supported) workaround" (as per Zabbix developers in https://support.zabbix.com/browse/ZBXNEXT-562 and https://support.zabbix.com/browse/ZBXNEXT-5611). Additional benefit is that fetching images for other webhooks will become relatively 'easy'. |
| v2.1x | Refactoring for deprecated or removed functions in Zabbix specifically targeting Zabbix 6.4. |
| v2.2x | Automatic setup and installation. |
| v2.xx | (Semi)Automatic updates of mailGraph (starting with code but at a later moment also for Zabbix related code via the Zabbix API). |

# Ideas
Always welcome! Brainfarts from my end:
| Enhancement |
| :---: |
| Ability to switch templates via custom Tags in a Trigger. |