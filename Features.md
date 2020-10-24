RSS Guard is simple (yet powerful) feed reader. It is able to fetch the most known feed formats, including RSS/RDF and ATOM. RSS Guard is developed on top of the [Qt library](http://qt-project.org/) and it supports these operating systems:

* Windows Vista and newer,
* GNU/Linux,
* Mac OS X,
* Android (buildable and running).

RSS Guard is written in C++. It is pretty fast even with tons of messages loaded. The core features are:

* **support for online feed synchronization via plugins**,
    * Tiny Tiny RSS (from RSS Guard 3.0.0),
    * Nextcloud News (from RSS Guard 3.1.0),
    * Inoreader (from RSS Guard 3.5.0),
    * Gmail with e-mail sending (from RSS Guard 3.7.1).
* core:
    * support for all feed formats (RSS/RDF/ATOM/JSON),
    * full support of podcasts (RSS/ATOM/JSON),
    * import/export of feeds to/from OPML 2.0,
    * possibility of using custom 3rd-party feed synchronization plugins,
    * feed metadata fetching including icons,
    * simple internal Chromium-based web viewer (or alternative version with simpler and much more lightweight internal viewer),
    * scriptable [message filtering](https://github.com/martinrotter/rssguard/wiki/Message-filtering),
    * downloader with own tab and support for up to 6 parallel downloads,
    * ability to cleanup internal message database with various options,
    * enhanced feed auto-updating with separate time intervals,
    * "portable" mode support with clever auto-detection,
    * feed categorization,
    * feed authentication (BASIC),
    * handles tons of messages & feeds,
    * ability to backup/restore database or settings,
    * fully-featured recycle bin,
    * multiple data backend support,
        * SQLite (in-memory DBs too),
        * MySQL.
    * ability to specify target database by its name (MySQL backend),
    * support for `feed://` URI scheme.
* user interface:
    * message list filter with regular expressions,
    * drap-n-drop for feed list,
    * able to show unread feeds/messages only,
    * can be controlled via keyboard,
    * fully adjustable toolbars (changeable buttons and style),
    * hideable main menu, toolbars and list headers,
    * Papirus-based default icon theme,
    * fully skinnable user interface + ability to create your own skins,
    * newspaper view,
    * tabbed interface,
    * ability to hide list of feeds/categories,
    * desktop integration via tray icon,
    * localisations to some languages,
    * ability to tweak columns in displayed list of messages.
* misc:
    * multi-platform,
    * simplicity,
    * no crazy dependencies,
    * open-source development model based on GNU GPL license, version 3,
    * Qt library is the only dependency,
    * open-source development model and friendly author waiting for your feedback,
    * no ads, no hidden costs.