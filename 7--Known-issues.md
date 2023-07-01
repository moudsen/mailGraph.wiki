# Known issues
* Due to a large principal code update from Zabbix v5.4.0 onwards the SCREENS functionality in mailGraph no longer functions correctly. SCREENS have moved to DASHBOARDS. Code is underway to allow mailGraph to pick up items from a Dashboard similar as it has worked before with a Screen. As a Dashboard is now a composite of many types of elements some more extensive coding and testing is required to make this work properly again.
* SwiftMailer is abandoned and replaced with Symphony/Mailer. Code refactor and testing required. Refer to "issues" for details. Functionality is untouched but is generated deprecation messages with using the internal Swiftmailer component of Zabbix. You can safely ignore the messages until the library has been replaced (provisioned version for mailGraph is v2.12).

# Details
Details and/or other issues can be found in the [[ "Issues" | https://github.com/moudsen/mailGraph/issues ]]  register.