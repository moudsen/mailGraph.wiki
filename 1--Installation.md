# Pre-requisites
The suggested installation path of the script, config and templates is on the same host where Zabbix lives but outside the actual Zabbix directory, although it is possible to run the script entirely somewhere else (the code is webhook based, picking up information from Zabbix is via the front-end login and API).

This code has been tested with Zabbix 5 on Linux with a local Postfix. Not sure if it can/will run in any Zabbix versions under 5 or on other environments as I have no facilities nor time available to test on any lower versions or other platforms. Do note that the coding provisioned is as agnostic to the platform as possible.

# I'm assuming
- That you have Composer, CURL and PHP installed
- You are familiar with "composer"
- You know how to configure and secure a webserver/virtual host (Apache, NGINX, etc.)
- That you are familiar with Zabbix (specifically for setting up "Actions")

The code has been tested with the following software versions:
- Zabbix 5.4.x, Zabbix 6.0.x LTS, Zabbix 6.4.x
- PHP v7.4.6 _(please migrate to PHP 8)_, PHP v8.2.7
- Swiftmailer v6.2.5. v6.2.6 **_(mailGraph v1 up till v2.11)_** (no longer verified by me for mailGraph v2.11 and later versions)
- PHPMailer 6.8.0+ **_(verified with mailGraph v2.12 onwards)_**
- Twig v3.3.0+ **_(verified with mailGraph v2.12 onwards)_**
- Curl 7.61.1+ **_(verified with mailGraph v2.x onwards)_** (called from PHP-Curl)

# Prepare the installation
- Download or clone this repository
- Pick a directory within a (virtual) host of your webserver
- Change working directory to this new/existing directory
- Create the directories
  - `config`
  - `images` (will be automatically created if missing)
  - `log` (will be automatically created if missing)
  - `templates`
  - `tmp` (will be automatically created if missing)
- Make sure the directories contain the right access rights for the web server (read/write for `images`, `log` and `tmp`)
  - MailGraph will throw an error from the Zabbix GUI if not set correctly and will stop processing
- Copy `.htaccess` to the main directory _(if not using Apache make sure your webserver denies http access to /config!)_
- Copy `mailGraph.php` to the main directory
- Install SwiftMailer (for mailGraph < v2.12)
  - `composer require swiftmailer/swiftmailer`
- Install PHPMailer (for mailGraph >= v2.12)
  - `composer require phpmailer/phpmailer`
- Install TWIG:
  - `composer require twig/twig`
- Copy `config/config.php` to the `/config` directory
- Copy `config/config.json.template` to the `/config` directory and rename to `config.json` (we will configure in the next step).
  - Use config.json.template.multigraph if you would like to add multiple periods of the same graph to the message!
- Copy `templates/html.template` and `templates/plain.template` to your `/templates` directory
- Ensure that the directories and contents is readable to the web server user, for example: `chown -R apache.apache *`.
- Copy `mailGraph.xml` to a location where you can upload the Media Type definition to Zabbix (we will load into / configure in Zabbix in the next steps under [[2- Configuration]])

# SwiftMailer

If you have switched to "phpmailer" the SwiftMailer package can be removed from your mailGraph installation:

`composer remove swiftmailer/swiftmailer`

# Composer

Please perform updates on composer on a regular basis:

`composer update`