![](https://github.com/moudsen/mailGraph/blob/main/images/mailGraph-small.png)

## mailGraph
_Current version: v2.17_

MailGraph is a Zabbix Media type that sends template based e-mails with one or more embedded images regarding a triggered problem.

* [[1- Installation]]
* [[2- Configuration]]
* [[3- Zabbix Tags and Macros]]
* [[4- Updating MailGraph]]
* [[5- Templates]]
* [[6- MailGraph logic]]
* [[7- Known issues]]
* [[8- Troubleshooting]]
* [[9- Roadmap]]
* [[A- Cleaning up LOG and IMAGES directory]]
* [[H- Usage hints and caveats]]
* [[L- Links]]
* [[Z- Zabbix developer/support related]]

## Feature list
- Configurable template (HTML and Plain Text) using "Twig" to allow for conditional markup and more (Responsive template to start with included)
- Embedding multiple periods (1-4) of the same Graph in the mail
- Fine tuning per Trigger via Tags (point to specific Graph, different periods of time)
- Mail server support for TLS