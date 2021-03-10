#Troubleshooting
In general if something goes wrong (no output), use the following sequence to identify where the error has occured (and raise an issue in this repository so I can take a look at it):
1. Goto Zabbix => Reports => Action Log and search for events with Status "Failed"
2. Note the itemId, triggerId and eventId from this event for testing the Media Type manually
3. If the popup message says "Syntax Error" something went wrong with the processing during the script. In this case you have to investigate a bit more what is happening.

The easiest way to test what is happening is to now goto Administration => Media types and hit the "Test" at the right hand side for MailGraph.
- Replace relevant macros with information (eventId, triggerId, itemId, recipient, baseUrl and URL) and hit "Test"
- The last line in the result or the log provided at the bottom will tell you what the problem is (most likely an access or connectivity issue)
- Fix accordingly and retry

To facilitate troubleshooting, you can:
- switch on debug logging (at Zabbix macro "debug" with value "1") to receive processing logs as attachment of an e-mail message (system wide)
- add a tag "debug" with value "1" to any Trigger to receive processing logs as attachment of an e-mail message (specific to this Trigger)
- switch on $cDebugMail in mailGraph.php to receive processing logs as attachment of an e-mail message (system wide)
- to have MailGraph store logs in the /log directory when $cDebug is switched on

In case of an issue that happens before an e-mail is sent, you can also perform a CLI based test:
- `php mailGraph.php test`

For this to work you need to configure the "cli_*" settings in config.json to make this work!

Last resort is to raise an issue in this repository and I will try to assist as soon as possible to fix it!