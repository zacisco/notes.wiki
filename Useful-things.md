# Postman
* [Postman Tricks and Tips](https://www.postman.com/praveendvd-public/workspace/postman-tricks-and-tips/)
***
# For Browsers
### Extentions
* [YouTube™ No Buffer - Stop Auto-playing](https://chrome.google.com/webstore/detail/youtube-no-buffer-stop-au/afgfpcfjdgakemlmlgadojdfnejkpegd?hl=en)
#### For Devs REST API Test
* [HoppScotch (aka Web Postman)](https://hoppscotch.io/), [GitHub Repo](https://github.com/hoppscotch/hoppscotch)
* [HoppScotch Chrome Ext](https://chrome.google.com/webstore/detail/hoppscotch-browser-extens/amknoiejhlmhancpahfcfcfhllgkpbld)
* [HoppScotch Firefox Ext](https://addons.mozilla.org/en-US/firefox/addon/hoppscotch/)
##### Chrome
* [Advanced REST client (Chrome)](https://chrome.google.com/webstore/detail/advanced-rest-client/hgmloofddffdnphfgcellkdfbfbjeloo)
* [Talend API Tester - Free Edition](https://chrome.google.com/webstore/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm)
##### Firefox
* [RESTClient, a debugger for RESTful web services.](https://addons.mozilla.org/en-US/firefox/addon/restclient/)
* [RESTED](https://addons.mozilla.org/en-US/firefox/addon/rested/)

### Scripts (Grace Monkey/Tampermonkey)
* [AliExpress Remove localized links](https://greasyfork.org/en/scripts/16734-aliexpress-remove-localized-links)
* [Stop autoplaying script in chromiun-based browsers](https://greasyfork.org/en/scripts/406420-youtube-click-to-play)
<details>
  <summary>My wide screen script for web telegram</summary>

```JavaScript
// ==UserScript==
// @name          WebogramZ/K Wide
// @description	  A dark theme for the Telegram Web application.
// @author        Z@C
// @icon          https://webk.telegram.org/assets/img/favicon-32x32.png
// @icon          https://webz.telegram.org/favicon-32x32.png
// @include       http://webz.telegram.org/*
// @include       https://webz.telegram.org/*
// @include       http://*.webz.telegram.org/*
// @include       https://*.webz.telegram.org/*
// @include       http://web.telegram.org/z/*
// @include       https://web.telegram.org/z/*
// @include       http://*.web.telegram.org/z/*
// @include       https://*.web.telegram.org/z/*
// @include       http://webk.telegram.org/*
// @include       https://webk.telegram.org/*
// @include       http://*.webk.telegram.org/*
// @include       https://*.webk.telegram.org/*
// @include       http://web.telegram.org/k/*
// @include       https://web.telegram.org/k/*
// @include       http://*.web.telegram.org/k/*
// @include       https://*.web.telegram.org/k/*
// @run-at        document-end
// @version       0.1
// ==/UserScript==
(function() {var css = [
	"/* FOR WIDEE */",
	".bubbles-inner {",
    "    width: 95%;",
	"    max-width: unset !important;",
	"}",
	".MessageList .messages-container {",
	"    width: 95% !important;",
	"    max-width: unset !important;",
	"}",
	".Message > .message-content-wrapper {",
	"    max-width: 85%;",
	"    float: right;",
	"}",
	".message-content:not(.document):not(.media):not(.web-page) {",
	"    max-width: 100%;",
	"}",
	".bubble-content .message {",
	"    max-width: unset !important;",
	"}",
	".bubble .service .is-date {",
	"    width: 95%;",
	"    max-width: unset !important;",
	"}",
	".chat-input,",
	"#MiddleColumn .middle-column-footer {",
	"    width: 95% !important;",
	"    max-width: unset !important;",
	"}",
	".chat-input .chat-input-container {",
	"    max-width: unset;",
	"}",
	"#MiddleColumn .Composer.hover-disabled {",
	"    visibility: hidden;",
	"}",
	".select-mode-active+.middle-column-footer .Composer {",
	"    position: unset !important;",
	"}",
	"/* FOR WIDEE END */"
].join("\n");
if (typeof GM_addStyle != "undefined") {
	GM_addStyle(css);
} else if (typeof PRO_addStyle != "undefined") {
	PRO_addStyle(css);
} else if (typeof addStyle != "undefined") {
	addStyle(css);
} else {
	var node = document.createElement("style");
	node.type = "text/css";
	node.appendChild(document.createTextNode(css));
	var heads = document.getElementsByTagName("head");
	if (heads.length > 0) {
		heads[0].appendChild(node);
	} else {
		// no head yet, stick it whereever
		document.documentElement.appendChild(node);
	}
}
})();
```
</details>

***
## Editors
### Lightweight notetaking and sketching app (help sign PDF)
* Xournal
* [Xournal++](https://xournalpp.github.io/) (fork Xournal)
### Alternative MS Project
* [ProjectLibre](https://www.projectlibre.com/)
* [GanttProject](https://www.ganttproject.biz/) - don't support MS Project (mpp) files. **Requires JavaFX**
***
## Linux
### Gnome
#### Extentions
* [TopIconsFix](https://extensions.gnome.org/extension/1674/topiconsfix/)
* [EasyScreenCast](https://extensions.gnome.org/extension/690/easyscreencast/)
***
### Other
#### MS Teams (official app)
Edit /usr/bin/teams and modify the line:
```
nohup "$TEAMS_PATH" "$@" --disable-namespace-sandbox --disable-setuid-sandbox > "$TEAMS_LOGS/teams-startup.log" 2>&1 &
```
to include the new option --disable-seccomp-filter-sandbox:
```
nohup "$TEAMS_PATH" "$@" --disable-seccomp-filter-sandbox --disable-namespace-sandbox --disable-setuid-sandbox > "$TEAMS_LOGS/teams-startup.log" 2>&1 &
```
but screen sharing don't work with **wayland** in app
***
#### Screen Share + Chromium-based Browsers + Wayland
enable `chrome://flags/#enable-webrtc-pipewire-capturer` flag in features
***
#### Run .desktop app with root prompt
use `Exec=pkexec app_name`