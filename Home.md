RSS Guard
=========

Welcome to RSS Guard wiki! Please, make yourself comfortable here.

Contacts
--------
* [author's e-mail](mailto:rotter.martinos@gmail.com),
* [IRC channel at freenode](http://webchat.freenode.net/?channels=#rssguard) (My nick is #skunkos, I am not available on IRC all day long.).

Donate
------
You can [support RSS Guard with tiny amounts of money via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=XMWPLPK893VH4).

[![Support RSS Guard now.](http://manlybeachrunningclub.com/wp-content/uploads/2015/01/paypal-donate-button115.png)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=XMWPLPK893VH4)

People who donated:

* Zdenek S. (Sweden)
* Eloi Garibaldi B.
* Jacob S.

I say "thank you" for all your support, donators.

Feeds & Videos
-----
* [video channel at YouTube](http://www.youtube.com/playlist?list=PL-75mFFA3wujyMyea6W1qJEV_ulh6433j),
* [screenshots](https://drive.google.com/folderview?id=0B8XNkQ-jUoBYdVRSNm1kQ3BUMzQ&usp=sharing).

Thanks to
-----
* **Elbert Pol** - huge contrubutions, including translating and testing in OS/2 environment.
* **Asen Anastassov** - testing, providing great feedback.
* **eson** - rock-solid translation into Sweden language.

Philosophy
----------
RSS Guard tends to be independent software. It's free, it's open-source. RSS Guard accepts donations but only to SUPPORT its development.

Versioning
----------
RSS Guard uses semantic versioning. The versioning scheme is `X.Y.Z`, where:

* `X` marks major release version. This number will change very rarely and indicates critical new changes breaking backward compatibility.
* `Y` indicates that there is new major feature available.
* `Z` indicates that there are newly fixed bugs or small features introduced.

Issue reporting
---------------
Please, report all issues/bugs/ideas to [Issues](https://github.com/martinrotter/rssguard/issues) section. Describe your problem as precisely as possible.

Compilation
------------
You need to compile RSS Guard if binary distribution is not available for your platform. Basic steps are really simple:
```
cd ...../rssguard-git-master
mkdir ../rssguard-build
cd ../rssguard-build
qmake ../rssguard-git-master/rssguard.pro -r CONFIG+=release
make
make install
```
RSS Guard is compilable only and only with Qt 5.6+. You also need C++ 11 compiler. Note that if you clone Git repository and you wish to make packages for Windows, then you must initialize all submodules within obtained repository before compilation.

If you need to have RSS Guard compiled without QtWebEngine module, you must use `USE_WEBENGINE=false` switch in `qmake` step.

For more information, refer to file [rssguard.pro](https://raw.githubusercontent.com/martinrotter/rssguard/master/rssguard.pro).

Generating debug log file
-------------------------
If you run into problems with RSS Guard and you need your problems fixed, you should provide log file from the time when problem occurred. RSS Guard writes all important information to standard output, which is usually calling terminal.

To redirect debug output of RSS Guard to log file, do this:

* Windows
  1. You need to open command line, run `CTRL + R` and write `cmd`.
  2. Navigate to your RSS Guard installation folder, `cd C:\Programs\rssguard\`. This is the folder which contains `rssguard.exe`.
  3. Enter `.\rssguard.exe > log.txt 2>&1`. RSS Guard will now start.
  4. Now try to simulate your problem.
  5. Attach generated `log.txt` file to your bug report.

* Linux
  1. You need to open command line, run terminal emulator.
  2. Navigate to your RSS Guard installation folder, `cd /my/root/rssguard'. This step is not usually needed.
  3. Enter `./rssguard > /home/<user>/log.txt 2>&1`. RSS Guard will now start.
  4. Now try to simulate your problem.
  5. Attach generated `log.txt` file to your bug report.

Portable setup
--------------
RSS Guard checks "home directory" (this is `C:\Users\<user>\` directory on Windows) for existence of file:
```
.rssguard\data\config\config.ini
```
If that file exists, then RSS Guard will use the file (non-portable settings). If this file is not found, then application will check if its root path (folder in which RSS Guard is installed) is writtable, and if it is, it will store settings in it, in subfolder:
```
data\config\config.ini
```
This is fully-portable mode.

Server/client cron-like mode (Not yet implemented!!!)
----------------------------
RSS Guard supports server/client mode which enables you to fetch your message to your data server and then use those data and view them in another RSS Guard instance.

On the server:

1. Install RSS Guard to your data server.
2. Install MariaDB SQL server.
3. Start SQL server and launch RSS Guard with GUI.
4. Set MariaDB SQL server as RSS Guard data storage and restart RSS Guard.
5. Setup RSS Guard to periodically check for feeds/messages updates and load desired feeds.
6. Now, start RSS Guard in non-gui minimal mode with `rssguard -c` command. You can start this command after your server boots.

Now your RSS Guard server instance is ready and running. It will check for new messages periodically and store them to MariaDB SQL server. This RSS Guard instance does not use any GUI elements, it should not display any windows, dialogs, whatever. You can quit this RSS Guard non-gui instance by simply killing it or (if you want to close it peacefully) by running RSS Guard again with `-q` switch.

Now, you need to setup your client. On the client machine:

1. Install and launch RSS Guard.
2. Set MariaDB SQL server as RSS Guard data storage and restart RSS Guard.
3. Now, you should see feeds/messages which were fetched by RSS Guard server instance.

Goal of this approach is that your RSS Guard server instance can run forever and check for new messages even when you sleep. You then just launch RSS Guard in your client machine, and all messages will be there.

Localizations
-------------
RSS Guard currently includes [many localizations](http://www.transifex.com/projects/p/rssguard).

If you are interested in creating translations for RSS Guard, then do this:

1. Go [here](http://www.transifex.com/projects/p/rssguard) and check status of currently supported localizations.
2. [Login](http://www.transifex.com/signin) (you can use social networks to login) and work on existing translations. If no translation team for your country/language exists, then ask for creating of localization team via the website.

Alternatively, you can check [localization files](https://github.com/martinrotter/rssguard/tree/master/localization) by yourself and use [Qt Linguist](http://doc.qt.io/qt-5/qtlinguist-index.html) for translating them.

**All translators commit themselves too keep their translations up-to-date. If some translations are not updated by their authors regularly and only small number of strings is translated, then those translations along with their teams will be eventually REMOVED from the project !!! At least 50% of strings must be translated for translation to being added to project.**