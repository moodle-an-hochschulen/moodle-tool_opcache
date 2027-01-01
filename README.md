moodle-tool_opcache
===================

[![Moodle Support](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmoodle-an-hochschulen%2Fmoodle-tool_opcache%2FMOODLE_503_STABLE%2Fversion.php&search=supported%5Cs%2A%3D%5Cs%2A%28%3F%3A%5C%5B%7Carray%5Cs%2A%5C%28%29%5Cs%2A%28%5Cd%290%3F%28%5Cd%2B%29&replace=%241.%242&label=Moodle&color=orange)](#requirements)
[![Moodle Plugin CI](https://github.com/moodle-an-hochschulen/moodle-tool_opcache/actions/workflows/moodle-plugin-ci.yml/badge.svg?branch=MOODLE_503_STABLE)](https://github.com/moodle-an-hochschulen/moodle-tool_opcache/actions?query=workflow%3A%22Moodle+Plugin+CI%22+branch%3AMOODLE_503_STABLE)
[![Moodle Marketplace](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fmarketplace.moodle.com%2Fplugins%2Ftool_opcache&search=Installations%3A%5Cs%2A%28%5Cd%2B%29&replace=%241%20sites&label=Moodle%20Marketplace&color=orange)](https://marketplace.moodle.com/plugins/tool_opcache)
[![CAMP](https://camp-registry.org/badge/tool_opcache.svg)](https://camp-registry.org/plugin/tool_opcache.html)
[![MDL Shield](https://img.shields.io/endpoint?url=https%3A%2F%2Fmdlshield.com%2Fapi%2Fbadge%2Ftool_opcache)](https://mdlshield.com/plugins/tool_opcache)
[![License GPL-3.0](https://img.shields.io/github/license/moodle-an-hochschulen/moodle-tool_opcache?color=lightgrey)](https://github.com/moodle-an-hochschulen/moodle-tool_opcache/blob/main/COPYING.txt)
[![GitHub contributors](https://img.shields.io/github/contributors/moodle-an-hochschulen/moodle-tool_opcache)](https://github.com/moodle-an-hochschulen/moodle-tool_opcache/graphs/contributors)

Moodle plugin which adds a PHP Opcache management GUI to Moodle site administration, a CLI tool to reset PHP Opcache and a Nagios check for PHP Opcache.


Requirements
------------

This plugin requires Moodle 5.3+


Motivation for this plugin
--------------------------

For performance reasons, Moodle should always be run with the Opcache PHP extension enabled. Unfortunately, PHP Opcache is kind of a black box and doesn't provide a management interface by default.

Luckily, there are some free Opcache management GUIs out there with Opcache-GUI by Andrew Collington (https://github.com/amnuts/opcache-gui) being the best-looking one. As a Moodle server administrator, you can just throw Opcache-GUI's single index.php file somewhere onto your Moodle server and get a Opcache management GUI instantly. However, this approach requires that you protect the Opcache-GUI from unauthorized access manually in your webserver and comes with the downside that Opcache-GUI is located outside Moodle.

For these reasons, we have packaged Opcache-GUI as a very simple Moodle admin tool providing it within Moodle site administration for Moodle administrators only.

As a companion feature to the Opcache-GUI which is used by Moodle administrators in the browser, we added a simple CLI tool to reset PHP Opcache from the command line.

Additionally as a companion feature to the Opcache-GUI which is used manually by Moodle administrators, we added a simple Nagios check for PHP Opcache which can be leveraged to monitor PHP Opcache usage automatically.


Installation
------------

Install the plugin like any other plugin to folder
/admin/tool/opcache

See http://docs.moodle.org/en/Installing_plugins for details on installing Moodle plugins


Usage & Settings
----------------

After installing the plugin, it is active and fully working.

To use the plugin, please visit:
Site administration -> Server -> Opcache management.

Opcache-GUI should be self-explanatory for experienced PHP administrators.
For additional documentation about the usage of Opcache-GUI, please refer to the Opcache-GUI documentation on https://github.com/amnuts/opcache-gui/blob/master/README.md.


Capabilities
------------

This plugin does not add any additional capabilities.


Scheduled Tasks
---------------

This plugin does not add any additional scheduled tasks.


Message providers
-----------------

This plugin does not add any additional message providers.


Checks API
----------

This plugin does not add any additional checks to the System status page.


CLI tools
---------

The CLI tool for PHP Opcache is found in the cli subdirectory of the plugin directory. It consists of two parts:

### cli/reset_opcache_web.php

This file has to be run within the PHP webserver environment and is thus shipped within this plugin. Its only purpose is to reset PHP Opcache within the PHP webserver environment instead of the PHP CLI environment.

### cli/reset_opcache.php

This file is a Moodle CLI script which can only be run on the command line. To be able to reset PHP Opcache with reset_opcache_web.php, you have to provide the full URL to reset_opcache_web.php as parameter.


Security mechanism:
As cli/reset_opcache_web.php will reset PHP opcache without any Moodle user authentication and as this could be abused for denial-of-service attacks, this CLI tool is disabled by default and cli/reset_opcache_web.php is protected by a secret key. This secret key is used internally by cli/reset_opcache.php to call cli/reset_opcache_web.php. Without submitting the correct secret key to cli/reset_opcache_web.php, cli/reset_opcache_web.php will not reset PHP opcache.

To enable this CLI tool, please add this setting to your config.php file:
```
$CFG->tool_opcache_reset_enabled = true;
```

The secret key is then generated automatically when cli/reset_opcache.php is run for the first time and it is stored in the plugin configuration in the Moodle database.

If you prefer to set the secret key yourself, for example to keep it out of the Moodle database, please add this setting to your config.php file and set this setting to an alphanumeric string of your choice:
```
$CFG->tool_opcache_reset_secretkey = 'P3ethed8yCrAYfshzUTsGVKwedwfNZE89o3L6JZqHKMa';
```

For backwards compatibility, setting this secret key in config.php also enables this CLI tool, even without the $CFG->tool_opcache_reset_enabled setting.


Example usage (run from the Moodle root directory):
```
sudo -u www-data /usr/bin/php public/admin/tool/opcache/cli/reset_opcache.php --url="https://example.com/admin/tool/opcache/cli/reset_opcache_web.php" --reset
```

For more information about the usage run:
```
sudo -u www-data /usr/bin/php public/admin/tool/opcache/cli/reset_opcache.php --help
```

If run successfully, the CLI script will return a clear message:
```
PHP opcache has been reset successfully on this server.
```

If run unsuccessfully, the CLI script will also return an error message.


Nagios check
------------

The Nagios check for PHP Opcache is found in the cli subdirectory of the plugin directory. It consists of two parts:

### cli/check_opcache_web.php

This file has to be run within the PHP webserver environment and is thus shipped within this plugin. Its only purpose is to collect some basic figures of the current PHP Opcache usage and to return them one figure per line.

### cli/check_opcache.php

This file is a Moodle CLI script which can only be run on the command line. It is intended to be used by Nagios / NRPE or compatible monitoring solutions. To be able to fetch the basic figures provided by check_opcache_web.php, you have to provide the full URL to check_opcache_web.php as parameter.


Security mechanism:
As cli/check_opcache_web.php will return some data about PHP opcache usage without any Moodle user authentication and as this might not be desired in all installations, the Nagios check is disabled by default and cli/check_opcache_web.php is protected by a secret key. This secret key is used internally by cli/check_opcache.php to call cli/check_opcache_web.php. Without submitting the correct secret key to cli/check_opcache_web.php, cli/check_opcache_web.php will not return any values.

To enable the Nagios check, please add this setting to your config.php file:
```
$CFG->tool_opcache_check_enabled = true;
```

The secret key is then generated automatically when cli/check_opcache.php is run for the first time and it is stored in the plugin configuration in the Moodle database.

If you prefer to set the secret key yourself, for example to keep it out of the Moodle database, please add this setting to your config.php file and set this setting to an alphanumeric string of your choice:
```
$CFG->tool_opcache_check_secretkey = 'P3ethed8yCrAYfshzUTsGVKwedwfNZE89o3L6JZqHKMa';
```

For backwards compatibility, setting this secret key in config.php also enables the Nagios check, even without the $CFG->tool_opcache_check_enabled setting.


Example usage (run from the Moodle root directory):
```
sudo -u www-data /usr/bin/php public/admin/tool/opcache/cli/check_opcache.php --url="https://example.com/admin/tool/opcache/cli/check_opcache_web.php" --warning=80 --critical=90
```

For more information about the usage run:
```
sudo -u www-data /usr/bin/php public/admin/tool/opcache/cli/check_opcache.php --help
```

The CLI script will return a string similar to:
```
OK - 28.5% cache used | used_pct=28.5%;80;90 hit_pct=72.95%; miss_pct=27.05%;
```


TLS certificate verification
----------------------------

If you provide a https URL to cli/reset_opcache.php or cli/check_opcache.php, the CLI script verifies the TLS certificate of the webserver before it submits the secret key to its web part.

If the webserver uses a self-signed certificate or a certificate from a private CA, or if the certificate does not match the hostname in the URL, the verification will fail. In this case, cli/reset_opcache.php will fail with a curl error and cli/check_opcache.php will report an UNKNOWN status with a curl error.

To solve this, either add your CA to the CA bundle which is used by PHP (curl.cainfo in php.ini) or, if you accept that the secret key could be captured by an attacker who is able to intercept the connection, switch the verification off by adding the --insecure option. With this option, neither the trust chain nor the hostname of the certificate is verified:
```
sudo -u www-data /usr/bin/php public/admin/tool/opcache/cli/reset_opcache.php --url="https://example.com/admin/tool/opcache/cli/reset_opcache_web.php" --reset --insecure
sudo -u www-data /usr/bin/php public/admin/tool/opcache/cli/check_opcache.php --url="https://example.com/admin/tool/opcache/cli/check_opcache_web.php" --warning=80 --critical=90 --insecure
```


Calling the webserver directly behind a reverse proxy
-----------------------------------------------------

The URL which you provide to cli/reset_opcache.php or cli/check_opcache.php has to match $CFG->wwwroot. Otherwise, Moodle redirects the request to the wwwroot URL and the CLI script fails with a corresponding error message, as it does not submit the secret key to another URL than the given one.

This is a problem if the CLI script has to call the local webserver directly instead of the public URL of the Moodle site, for example if Moodle runs behind a reverse proxy or a load balancer and you want to reset or check PHP Opcache of one particular webserver. In this case, provide the URL with the IP address or the internal hostname of the webserver and add the hostname of $CFG->wwwroot with the --domain option. The CLI script will then send this hostname as Host header to the webserver:
```
sudo -u www-data /usr/bin/php public/admin/tool/opcache/cli/reset_opcache.php --url="https://127.0.0.1/admin/tool/opcache/cli/reset_opcache_web.php" --domain=example.com --reset --insecure
sudo -u www-data /usr/bin/php public/admin/tool/opcache/cli/check_opcache.php --url="https://127.0.0.1/admin/tool/opcache/cli/check_opcache_web.php" --domain=example.com --warning=80 --critical=90 --insecure
```

Please note:
* The --domain option only accepts a plain hostname or IP address without protocol and path. If $CFG->wwwroot contains a port, you might have to add this port to the domain (for example --domain=example.com:8443), depending on how your webserver determines its server port.
* The --insecure option is needed in this example as the TLS certificate of the webserver can't match the IP address in the URL. It is not needed if you provide a http URL or if the certificate matches the hostname in the URL.
* The protocol of the URL still has to match the protocol of $CFG->wwwroot, unless $CFG->sslproxy is enabled in config.php.


Debugging the CLI tools
-----------------------

If cli/reset_opcache.php or cli/check_opcache.php does not work as expected, add the --verbose option. The CLI script will then print verbose information about the request to its web part (connection, TLS handshake, request and response headers) to STDERR. The secret key is not part of this output.
```
sudo -u www-data /usr/bin/php public/admin/tool/opcache/cli/check_opcache.php --url="https://example.com/admin/tool/opcache/cli/check_opcache_web.php" --warning=80 --critical=90 --verbose
```


Expert settings for config.php
------------------------------

There are expert settings without GUI setting which can be defined in config.php to customize this plugin in expert scenarios:

* `$CFG->tool_opcache_reset_enabled` and `$CFG->tool_opcache_reset_secretkey`, which are described in the "CLI tools" section above.
* `$CFG->tool_opcache_check_enabled` and `$CFG->tool_opcache_check_secretkey`, which are described in the "Nagios check" section above.

Apart from these settings, there aren't any further expert settings.


How this plugin works
---------------------

This plugin works in a really simple way. It adds an admin tool page to Moodle's site administration tree and restricts access to this admin tool page to Moodle administrators (and other users having the moodle/site:config capability). Opcache-GUI is shipped as a library file with this plugin and is just included on the admin tool page.


Backup & Restore
----------------

This plugin does not store any data which is relevant for / included in backup & restore.


Security considerations
-----------------------

The Opcache-GUI was added as a library to this Moodle plugin and was renamed to /lib/opcache-gui/index.php.inc. It is only run through the plugin's admin page, where access is controlled by Moodle's capability checks and where its write operations are protected with Moodle's sesskey.

The library file refuses to run if it is requested directly by a browser, and on Apache webservers a .htaccess file additionally denies such requests. On other webservers, a direct request might return the source code of the library file as plain text, which is not a problem as this code is publicly available anyway.


Theme support
-------------

This plugin is developed and tested on Moodle Core's Boost theme.
It should also work with Boost child themes, including Moodle Core's Classic theme. However, we can't support any other theme than Boost.


Plugin repositories
-------------------

This plugin is published and regularly updated in the Moodle plugins repository:
https://marketplace.moodle.com/plugins/tool_opcache

The latest development version can be found on Github:
https://github.com/moodle-an-hochschulen/moodle-tool_opcache


Deployment recommendations
--------------------------

Please use only the tagged releases of this plugin on your productive Moodle sites. In the Git repository, each official release has a corresponding tag.

The branches of the Git repository, namely main and the MOODLE_xxx_STABLE branches, contain the ongoing development of this plugin. We do our best to keep them in a working and production-ready state, but a commit on these branches may not have passed all automated tests yet or a backported change may contain glitches which have not been spotted yet and which need further fixing. In very rare cases, the history of a branch may even be rewritten by a force-push, which may break your deployment if you simply pull a branch.

If you deploy a tagged release instead, you can be sure that all automated tests have passed and that you deploy exactly the releases which we consider stable.


Bug and problem reports / Support requests
------------------------------------------

This plugin is carefully developed and thoroughly tested, but bugs and problems can always appear.

Please report bugs and problems on Github:
https://github.com/moodle-an-hochschulen/moodle-tool_opcache/issues

We will do our best to solve your problems, but please note that due to limited resources we can't always provide per-case support.


Security issues
---------------

Security issues are handled in a separate process and must not be reported as public issues. Please see the file SECURITY.md of this plugin for details.


Feature proposals
-----------------

Due to limited resources, the functionality of this plugin is primarily implemented for our own local needs and published as-is to the community. We are aware that members of the community will have other needs and would love to see them solved by this plugin.

Please issue feature proposals on Github:
https://github.com/moodle-an-hochschulen/moodle-tool_opcache/issues

Please create pull requests on Github:
https://github.com/moodle-an-hochschulen/moodle-tool_opcache/pulls

We are always interested to read about your feature proposals or even get a pull request from you, but please accept that we can handle your issues only as feature _proposals_ and not as feature _requests_.


Moodle release support
----------------------

Due to limited resources, this plugin is only maintained for the most recent major release of Moodle as well as the most recent LTS release of Moodle. Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.

Apart from these maintained releases, previous versions of this plugin which work in legacy major releases of Moodle are still available as-is without any further updates. The only exception are security fixes, which are backported to more Moodle releases. Please see the file SECURITY.md of this plugin for details.

There may be several weeks after a new major release of Moodle has been published until we can do a compatibility check and fix problems if necessary. If you encounter problems with a new major release of Moodle - or can confirm that this plugin still works with a new major release - please let us know on Github.

If you are running a legacy version of Moodle, but want or need to run the latest version of this plugin, you can get the latest version of the plugin, remove the line starting with $plugin->requires from version.php and use this latest plugin version then on your legacy Moodle. However, please note that you will run this setup completely at your own risk. We can't support this approach in any way and there is an undeniable risk for erratic behavior.


PHP support
-----------

This plugin is developed and primarily tested on the latest PHP version which is supported by the underlying Moodle core release.
In addition, it is automatically tested by Moodle Plugin CI on the older PHP versions which are supported by this Moodle core release.

If you are interested in the details, please have a look at the PHP versions which are tested for each Moodle core release:
https://github.com/moodle-an-hochschulen/moodle-workflows/blob/main/.github/workflows/moodle-plugin-ci.matrix/matrix.json


Upgrading from previous versions
--------------------------------

This plugin should be updatable in a straightforward way, updating from one arbitrary release to another subsequent arbitrary release.

We try to avoid breaking changes as possible. But if they cannot be avoided, they are mentioned in the CHANGES.md files. Thus, please read that file thoroughly when updating the plugin.


Translating this plugin
-----------------------

This Moodle plugin is shipped with an english language pack only. All translations into other languages must be managed through AMOS (https://lang.moodle.org) by what they will become part of Moodle's official language pack.

As the plugin creator, we manage the translation into german for our own local needs on AMOS. Please contribute your translation into all other languages in AMOS where they will be reviewed by the official language pack maintainers for Moodle.


Browser support
---------------

This plugin is mainly developed and tested on Firefox and automatically tested on Chrome.
However, it is expected to work with all browsers which are supported by Moodle core.

If spot any glitch in a particular browser, please raise a ticket on Github with screenshots and steps to reproduce.


Dark mode support
-----------------

This plugin is primarily developed on Moodle Core's light mode.
However, we do spot checks in dark mode as well and try to make sure that the Moodle user experience in dark mode is not impeded by this plugin.

If spot any glitch in dark mode which is caused by this plugin, please raise a ticket on Github with screenshots and steps to reproduce.


Right-to-left support
---------------------

This plugin has not been tested with Moodle's support for right-to-left (RTL) languages.
If you want to use this plugin with a RTL language and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Moodle Workplace™ support
-------------------------

This plugin has not been tested on [Moodle Workplace™](https://moodle.com/products/workplace).
If you want to use this plugin on Moodle Workplace™ and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Maintainers
-----------

The plugin is maintained by\
Moodle an Hochschulen e.V.


Copyright
---------

The copyright of this plugin is held by\
Moodle an Hochschulen e.V.

Individual copyrights of individual developers are tracked in PHPDoc comments and Git commits.


Initial copyright
-----------------

This plugin was initially built, maintained and published by\
Ulm University\
Communication and Information Centre (kiz)\
Alexander Bias

It was contributed to the Moodle an Hochschulen e.V. plugin catalogue in 2022.


Credits
-------

This Moodle plugin is only a simple wrapper for Opcache-GUI by Andrew Collington.
Andrew owns all copyrights for Opcache-GUI and maintains this tool on https://github.com/amnuts/opcache-gui.

The Nagios check in this plugin was inspired by code by Mikanoshi which is published on https://exchange.icinga.com/Mikanoshi/PHP+opcache+monitoring+plugin.


Use of AI coding tools
----------------------

We would like to state that AI coding tools are used in the development and maintenance of this plugin. Their work is not necessarily marked as such, neither in the code nor in the Git commit messages or in the authorship of the Git commits.

However, all code changes, including code which was created or modified by AI coding tools, are reviewed by a human plugin maintainer.


License
-------

This plugin is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This plugin is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

The full text of the license is shipped with this plugin in the file COPYING.txt and is also available on https://www.gnu.org/licenses/gpl-3.0.html.
