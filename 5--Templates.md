MailGraph uses TWIG as the template processor, where the following macros are available for your convenience in combination with the flexibility of in-template functions (like "if" statements).

Feel free to adjust the html.template and plain.template files as you see fit for your situation!

Values available:

| TWIG macro | Description |
| :--- | :--- |
| `{{ baseURL }}` | Base url of the Zabbix system (use for references to API and login) |
| `{{ TRIGGER_ID }}` | Id of the applicable trigger |
| `{{ TRIGGER_DESCRIPTION }}` | Raw trigger description (note: macros are not parsed!) |
| `{{ TRIGGER_COMMENTS }}` | Comments of the trigger |
| `{{ TRIGGER_URL }}` | URL of the trigger form in Zabbix |
| `{{ ITEM_ID }}` | Id of the associated item to the trigger |
| `{{ ITEM_KEY }}` | Key of the item |
| `{{ ITEM_NAME }}` | Item name |
| `{{ ITEM_DESCRIPTION }}` | Description of the item |
| `{{ ITEM_LASTVALUE }}` | Last value of the item |
| `{{ ITEM_PREVIOUSVALUE }}` | The value of the before LASTVALUE |
| `{{ ITEM_URL }}` | URL of the item form in Zabbix |
| `{{ HOST_ID }}` | Id of the associated host to the item |
| `{{ HOST_NAME }}` | The name of the host |
| `{{ HOST_ERROR }}` | Last error state of the applicable host |
| `{{ HOST_DESCRIPTION }}` | Description of the host |
| `{{ HOST_URL }}` | URL of the host form in Zabbix |
| `{{ EVENT_ID }}` | Id of the associated event |
| `{{ EVENT_NAME }}` | Name of the event (note: macros are parsed!) |
| `{{ EVENT_OPDATA }}` | Associated operational data of the vent |
| `{{ EVENT_VALUE }}` | event state (0=Recovered, 1=Triggered/Active) |
| `{{ EVENT_SEVERITY }}` | Severity of the event |
| `{{ EVENT_STATUS }}` | Status of the event |
| `{{ EVENT_URL }}` | URL of the event details in Zabbix |
| `{{ GRAPH_ID }}` | Id of the associated graph to the Trigger |
| `{{ GRAPH_NAME }}` | The (Zabbix) name of this graph |
| `{{ <GRAPHS>.URL }}` | (Array) URL to the graph (assuming script produces to an accessible location for plain mails). |
| `{{ <GRAPHS>.HEADER }}` | (Array) Header of the graph. | |
| `{{ <GRAPHS>.CID }}` | (Array) IMG embed string (`<img src="{{ <GRAPHS>.CID }}" />`). |
| `{{ GRAPH_MATCH }}` | Whether the located graph directly relates to the main trigger item or not ('Exact','Other') |
| `{{ LOG_HTML }}` | Script log in HTML format |
| `{{ LOG_PLAIN }}` | Script log in PLAIN text format |

You can define _CUSTOM_ information that is passed from Zabbix by introducing a Macro in Zabbix in the MailGraph Media type of which the name starts with 'info'. Each `infoXXX` will be made available for use in the template as `{{ infoXXX }}` with exactly the same name and will be HTML-escaped automatically. 

This allows you to add _any_ other information you want to pass from Zabbix straight into the template ...