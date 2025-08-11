# Quick start guide

## Prerequisites

Xows is not (for now) a standalone application but a Web Client, it therefore needs some prerequisites.

#### An HTTP(S) Web Server (or simply, a Web Hosting space)
Since it is a Web Client, it works only inside a browser window as a web page (it needs a web page as "entry point"). Therefore, to run and use it, you need to deploy it on a web server and accessing it through an URL, like any other web site. It however does not require any other thing than proper HTTP access to script and asset files. No need for database nor specific CGI/Php configuration.

#### A WebSocket-capable XMPP Server
Since it is only a Client that works over WebSocket protocol, you'll have to connect it to an **XMPP server that allows WebSocket connection**. Majors XMPP service software (Prosody, Ejabberd, etc.) now provides such feature, but they usually needs specific configuration to enable it.

## Installation / deployment

The deployment is fairly straightforward, you simply have to put Xows files into your web hosting space, making them accessible like a web site. 

### Web Portal setup

The web client itself needs an HTML page as "entry point". This page must load application script (JavaScript) files using `<script>` element within HTML `<header>`, and have another `<script>` section where application options are defined and application initialization function is called (to run the application). Examples for such web page are provided here:

- [index.html](https://github.com/iquercorb/xows/blob/main/index.html)
- [debug.html](https://github.com/iquercorb/xows/blob/main/debug.html)

Notice that on client browser side, the application will dynamically download then incorporates its assets (interface) within this web page. The HTML page `<body>` will be filled with application GUI, style sheets will also be loaded and even dynamically generated in part.

**The HTML "entry point" web page does not necessarily have to lie aside Xows files**, you can put the Xows files within a subfolder. In this case, take care to properly setup scripts path and adjust configuration accordingly to allow application to found asset files. As example, here is how you should modify the provided example [index.html](https://github.com/iquercorb/xows/blob/main/index.html) page in case you put Xows files within an `xows` subfolder:

``` html
<script src="xows/xows.min.js"></script>
```
``` js
  // Set options
  const options = {
    // Base configuration
    "lib_path"            : "/xows",                                //< Path to XOWS files (relative to HTTP base URL)
```

### XMPP connection configuration

Xows does not (for now) allow final user to choose the XMPP server he want to connect to. This is configured via a global option defined within the HTML entry point:

``` js
    // XMPP/Websocket configuration
    "xmpp_url"            : "wss://example.com/xmpp-websocket/",    //< XMPP server Websocket address
```

Notice that the only required thing is this URL to be accessible from the user browser. It is indeed the user browser that connects to the XMPP server via WebSocket, not *your* web server.

## Configuration

Xows provides global options that allow you to customize some aspect of the application behavior. Here are the detailed explanation of each of them.

### Library base configuration

#### `lib_path`
``` js
"lib_path"            : "/",          //< Path to XOWS files (relative to HTTP base URL)
```
This the path to subfolder where client browser can found (download) application asset files. This path is appended to Web Portal base URL. For example, if the web portal is accessible at the URL `https://example.org/` and this option set to "/path/to/xows/files",  asset files will be downloaded at  `https://example.org/path/to/xows/files/`.

#### `lib_verbose`
``` js
"lib_verbose"         : 1,            //< Console log verbosity level from 0 (nothing) to 3 (too much)
```
This define the verbosity level of the application in the browser console. It can be set from `0` to `3`:
- `0` : Disable all output except fatal errors.
- `1` : Warnings and fatal errors only.
- `2` : All application logs.
- `3` : Application logs and every XMPP/WebSocket communication data. This level is debug purpose only.

### Asset download options

#### `tpl_load_mincss`
``` js
"tpl_load_mincss"     : true,         //< Load minified CSS theme file (disable it for theme edit/debug purpose)
```
This indicates to load the `style.min.css` file rather than `style.css` file from the selected theme. Unless you use your own theme that does not provide a `style.min.css` this option should preferably still enabled. This may however be used for development or debugging purpose.

#### `tpl_force_uncache`
``` js
"tpl_force_uncache"   : false,        //< Prevent browser cache (force reload assets by appending URL suffix)
```
This indicates to append random prefixes to all URL used to download asset files, in the fashion `/asset.html?x9lmb7` to ensure browser will not use its cached data. Unless for development or debugging, this option should be disabled.

