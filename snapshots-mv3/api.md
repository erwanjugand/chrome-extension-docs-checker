> Documentation index: https://developer.chrome.com/docs/extensions/reference/api/llms.txt

Most extensions need access to one or more Chrome Extensions APIs to function. This API reference describes the APIs available
for use in extensions and presents example use cases.

Beginning in Chrome 148, these APIs are also available under the `browser`
namespace as a cross-browser alternative to `chrome`. See
[The browser namespace](https://developer.chrome.com/docs/extensions/develop/concepts/browser-namespace.md.txt)
for adoption guidance.

## Common Extensions API features

An Extensions API consists of a namespace containing methods and properties for doing extensions work, and usually, but not
always, manifest fields for the `manifest.json` file. For example, the `browser.action` namespace requires an `"action"` object
in the manifest. Many APIs also require [permissions](https://developer.chrome.com/docs/extensions/mv3/declare_permissions) in the manifest.

Methods in extension APIs are **asynchronous** unless stated otherwise. Asynchronous methods return immediately, without waiting
for the operation that calls them to finish. Use [promises](https://developer.mozilla.org/docs/Learn/JavaScript/Asynchronous/Promises) to get the results of these asynchronous methods.

> [!IMPORTANT]
> Manifest V3 is supported generally in Chrome 88 or later. For extension features added in later Chrome versions, see the API reference documentation for support information. If your extension requires a specific API, you can specify a minimum chrome version in the manifest file.

## Chrome Extension APIs

[accessibilityFeatures](https://developer.chrome.com/docs/extensions/reference/api/accessibilityFeatures.md.txt)
:

    Use the `chrome.accessibilityFeatures` API to manage Chrome's accessibility features. This API relies on the [ChromeSetting prototype of the type API](https://developer.chrome.com/docs/extensions/reference/types/#ChromeSetting) for getting and setting individual accessibility features. In order to get feature states the extension must request `accessibilityFeatures.read` permission. For modifying feature state, the extension needs `accessibilityFeatures.modify` permission. Note that `accessibilityFeatures.modify` does not imply `accessibilityFeatures.read` permission.


[action](https://developer.chrome.com/docs/extensions/reference/api/action.md.txt)
:
    Chrome 88+ browser.\* since Chrome 148 MV3+

    Use the `chrome.action` API to control the extension's icon in the Google Chrome toolbar.


[alarms](https://developer.chrome.com/docs/extensions/reference/api/alarms.md.txt)
:

    Use the `browser.alarms` API to schedule code to run periodically or at a specified time in the future.


[audio](https://developer.chrome.com/docs/extensions/reference/api/audio.md.txt)
:
    Chrome 59+ browser.\* since Chrome 148 ChromeOS only

    The `browser.audio` API is provided to allow users to get information about and control the audio devices attached to the system. This API is currently only available in kiosk mode for ChromeOS.


[bookmarks](https://developer.chrome.com/docs/extensions/reference/api/bookmarks.md.txt)
:

    Use the `chrome.bookmarks` API to create, organize, and otherwise manipulate bookmarks. Also see [Override Pages](https://developer.chrome.com/docs/extensions/override), which you can use to create a custom Bookmark Manager page.


[browsingData](https://developer.chrome.com/docs/extensions/reference/api/browsingData.md.txt)
:

    Use the `chrome.browsingData` API to remove browsing data from a user's local profile.


[certificateProvider](https://developer.chrome.com/docs/extensions/reference/api/certificateProvider.md.txt)
:
    Chrome 46+ browser.\* since Chrome 148 ChromeOS only

    Use this API to expose certificates to the platform which can use these certificates for TLS authentications.


[commands](https://developer.chrome.com/docs/extensions/reference/api/commands.md.txt)
:

    Use the commands API to add keyboard shortcuts that trigger actions in your extension, for example, an action to open the browser action or send a command to the extension.


[contentSettings](https://developer.chrome.com/docs/extensions/reference/api/contentSettings.md.txt)
:

    Use the `chrome.contentSettings` API to change settings that control whether websites can use features such as cookies, JavaScript, and plugins. More generally speaking, content settings allow you to customize Chrome's behavior on a per-site basis instead of globally.


[contextMenus](https://developer.chrome.com/docs/extensions/reference/api/contextMenus.md.txt)
:

    Use the `chrome.contextMenus` API to add items to Google Chrome's context menu. You can choose what types of objects your context menu additions apply to, such as images, hyperlinks, and pages.


[cookies](https://developer.chrome.com/docs/extensions/reference/api/cookies.md.txt)
:

    Use the `chrome.cookies` API to query and modify cookies, and to be notified when they change.


[debugger](https://developer.chrome.com/docs/extensions/reference/api/debugger.md.txt)
:

    The `chrome.debugger` API serves as an alternate transport for Chrome's [remote debugging protocol](https://developer.chrome.com/devtools/docs/debugger-protocol). Use `chrome.debugger` to attach to one or more tabs to instrument network interaction, debug JavaScript, mutate the DOM and CSS, and more. Use the [`Debuggee`](https://developer.chrome.com/docs/extensions/reference/api.md.txt#type-Debuggee) property `tabId` to target tabs with `sendCommand` and route events by `tabId` from `onEvent` callbacks.


[declarativeContent](https://developer.chrome.com/docs/extensions/reference/api/declarativeContent.md.txt)
:

    Use the `chrome.declarativeContent` API to take actions depending on the content of a page, without requiring permission to read the page's content.


[declarativeNetRequest](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest.md.txt)
:
    Chrome 84+ browser.\* since Chrome 148

    The `chrome.declarativeNetRequest` API is used to block or modify network requests by specifying declarative rules. This lets extensions modify network requests without intercepting them and viewing their content, thus providing more privacy.


[desktopCapture](https://developer.chrome.com/docs/extensions/reference/api/desktopCapture.md.txt)
:

    The Desktop Capture API captures the content of the screen, individual windows, or individual tabs.


[devtools.inspectedWindow](https://developer.chrome.com/docs/extensions/reference/api/devtools/inspectedWindow.md.txt)
:

    Use the `chrome.devtools.inspectedWindow` API to interact with the inspected window: obtain the tab ID for the inspected page, evaluate the code in the context of the inspected window, reload the page, or obtain the list of resources within the page.


[devtools.network](https://developer.chrome.com/docs/extensions/reference/api/devtools/network.md.txt)
:

    Use the `chrome.devtools.network` API to retrieve the information about network requests displayed by the Developer Tools in the Network panel.


[devtools.panels](https://developer.chrome.com/docs/extensions/reference/api/devtools/panels.md.txt)
:

    Use the `chrome.devtools.panels` API to integrate your extension into Developer Tools window UI: create your own panels, access existing panels, and add sidebars.


[devtools.performance](https://developer.chrome.com/docs/extensions/reference/api/devtools/performance.md.txt)
:
    Chrome 129+ browser.\* since Chrome 152

    Use the `chrome.devtools.performance` API to listen to recording status updates in the Performance panel in DevTools.


[devtools.recorder](https://developer.chrome.com/docs/extensions/reference/api/devtools/recorder.md.txt)
:
    Chrome 105+ browser.\* since Chrome 152

    Use the `chrome.devtools.recorder` API to customize the Recorder panel in DevTools.


[dns](https://developer.chrome.com/docs/extensions/reference/api/dns.md.txt)
:
    Dev channel

    Use the `browser.dns` API for dns resolution.


[documentScan](https://developer.chrome.com/docs/extensions/reference/api/documentScan.md.txt)
:
    Chrome 44+ browser.\* since Chrome 148 ChromeOS only

    Use the `chrome.documentScan` API to discover and retrieve images from attached document scanners.


[dom](https://developer.chrome.com/docs/extensions/reference/api/dom.md.txt)
:
    Chrome 88+ browser.\* since Chrome 148

    Use the `browser.dom` API to access special DOM APIs for Extensions


[downloads](https://developer.chrome.com/docs/extensions/reference/api/downloads.md.txt)
:

    Use the `chrome.downloads` API to programmatically initiate, monitor, manipulate, and search for downloads.


[enterprise.deviceAttributes](https://developer.chrome.com/docs/extensions/reference/api/enterprise/deviceAttributes.md.txt)
:
    Chrome 46+ browser.\* since Chrome 148 ChromeOS only [Requires policy](https://support.google.com/chrome/a/answer/9296680)

    Use the `chrome.enterprise.deviceAttributes` API to read device attributes. Note: This API is only available to extensions force-installed by enterprise policy.


[enterprise.hardwarePlatform](https://developer.chrome.com/docs/extensions/reference/api/enterprise/hardwarePlatform.md.txt)
:
    Chrome 71+ browser.\* since Chrome 148 [Requires policy](https://support.google.com/chrome/a/answer/9296680)

    Use the `chrome.enterprise.hardwarePlatform` API to get the manufacturer and model of the hardware platform where the browser runs. Note: This API is only available to extensions installed by enterprise policy.


[enterprise.login](https://developer.chrome.com/docs/extensions/reference/api/enterprise/login.md.txt)
:
    Chrome 139+ browser.\* since Chrome 148 ChromeOS only [Requires policy](https://support.google.com/chrome/a/answer/9296680)

    Use the `chrome.enterprise.login` API to exit Managed Guest sessions. Note: This API is only available to extensions installed by enterprise policy in ChromeOS Managed Guest sessions.


[enterprise.networkingAttributes](https://developer.chrome.com/docs/extensions/reference/api/enterprise/networkingAttributes.md.txt)
:
    Chrome 85+ browser.\* since Chrome 148 ChromeOS only [Requires policy](https://support.google.com/chrome/a/answer/9296680)

    Use the `chrome.enterprise.networkingAttributes` API to read information about your current network. Note: This API is only available to extensions force-installed by enterprise policy.


[enterprise.platformKeys](https://developer.chrome.com/docs/extensions/reference/api/enterprise/platformKeys.md.txt)
:
    ChromeOS only [Requires policy](https://support.google.com/chrome/a/answer/9296680)

    Use the `chrome.enterprise.platformKeys` API to generate keys and install certificates for these keys. The certificates will be managed by the platform and can be used for TLS authentication, network access or by other extension through chrome.platformKeys.


[events](https://developer.chrome.com/docs/extensions/reference/api/events.md.txt)
:

    The `browser.events` namespace contains common types used by APIs dispatching events to notify you when something interesting happens.


[extension](https://developer.chrome.com/docs/extensions/reference/api/extension.md.txt)
:

    The `chrome.extension` API has utilities that can be used by any extension page. It includes support for exchanging messages between an extension and its content scripts or between extensions, as described in detail in [Message Passing](https://developer.chrome.com/docs/extensions/messaging).


[extensionTypes](https://developer.chrome.com/docs/extensions/reference/api/extensionTypes.md.txt)
:

    The `browser.extensionTypes` API contains type declarations for Chrome extensions.


[fileBrowserHandler](https://developer.chrome.com/docs/extensions/reference/api/fileBrowserHandler.md.txt)
:
    ChromeOS only Foreground only

    Use the `chrome.fileBrowserHandler` API to extend the Chrome OS file browser. For example, you can use this API to enable users to upload files to your website.


[fileSystemProvider](https://developer.chrome.com/docs/extensions/reference/api/fileSystemProvider.md.txt)
:
    ChromeOS only

    Use the `chrome.fileSystemProvider` API to create file systems, that can be accessible from the file manager on Chrome OS.


[fontSettings](https://developer.chrome.com/docs/extensions/reference/api/fontSettings.md.txt)
:

    Use the `chrome.fontSettings` API to manage Chrome's font settings.


[gcm](https://developer.chrome.com/docs/extensions/reference/api/gcm.md.txt)
:

    Use `chrome.gcm` to enable apps and extensions to send and receive messages through [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/) (FCM).


[history](https://developer.chrome.com/docs/extensions/reference/api/history.md.txt)
:

    Use the `chrome.history` API to interact with the browser's record of visited pages. You can add, remove, and query for URLs in the browser's history. To override the history page with your own version, see [Override Pages](https://developer.chrome.com/extensions/develop/ui/override-chrome-pages).


[i18n](https://developer.chrome.com/docs/extensions/reference/api/i18n.md.txt)
:

    Use the `browser.i18n` infrastructure to implement internationalization across your whole app or extension.


[identity](https://developer.chrome.com/docs/extensions/reference/api/identity.md.txt)
:

    Use the `chrome.identity` API to get OAuth2 access tokens.


[idle](https://developer.chrome.com/docs/extensions/reference/api/idle.md.txt)
:

    Use the `browser.idle` API to detect when the machine's idle state changes.


[input.ime](https://developer.chrome.com/docs/extensions/reference/api/input/ime.md.txt)
:
    ChromeOS only

    Use the `chrome.input.ime` API to implement a custom IME for Chrome OS. This allows your extension to handle keystrokes, set the composition, and manage the candidate window.


[instanceID](https://developer.chrome.com/docs/extensions/reference/api/instanceID.md.txt)
:
    Chrome 44+ browser.\* since Chrome 148

    Use `chrome.instanceID` to access the Instance ID service.


[loginState](https://developer.chrome.com/docs/extensions/reference/api/loginState.md.txt)
:
    Chrome 78+ browser.\* since Chrome 148 ChromeOS only

    Use the `chrome.loginState` API to read and monitor the login state.


[management](https://developer.chrome.com/docs/extensions/reference/api/management.md.txt)
:

    The `browser.management` API provides ways to manage installed apps and extensions.


[mimeHandler](https://developer.chrome.com/docs/extensions/reference/api/mimeHandler.md.txt)
:
    Chrome 151+

    Use the `browser.mimeHandler` API to handle MIME type streams in third-party extensions.


[notifications](https://developer.chrome.com/docs/extensions/reference/api/notifications.md.txt)
:

    Use the `chrome.notifications` API to create rich notifications using templates and show these notifications to users in the system tray.


[offscreen](https://developer.chrome.com/docs/extensions/reference/api/offscreen.md.txt)
:
    Chrome 109+ browser.\* since Chrome 148 MV3+

    Use the `offscreen` API to create and manage offscreen documents.


[omnibox](https://developer.chrome.com/docs/extensions/reference/api/omnibox.md.txt)
:

    The omnibox API allows you to register a keyword with Google Chrome's address bar, which is also known as the omnibox.


[pageCapture](https://developer.chrome.com/docs/extensions/reference/api/pageCapture.md.txt)
:

    Use the `chrome.pageCapture` API to save a tab as MHTML.


[permissions](https://developer.chrome.com/docs/extensions/reference/api/permissions.md.txt)
:

    Use the `browser.permissions` API to request [declared optional permissions](https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions.md.txt) at run time rather than install time, so users understand why the permissions are needed and grant only those that are necessary.


[platformKeys](https://developer.chrome.com/docs/extensions/reference/api/platformKeys.md.txt)
:
    Chrome 45+ browser.\* since Chrome 148 ChromeOS only

    Use the `chrome.platformKeys` API to access client certificates managed by the platform. If the user or policy grants the permission, an extension can use such a certficate in its custom authentication protocol. E.g. this allows usage of platform managed certificates in third party VPNs (see [chrome.vpnProvider](https://developer.chrome.com/docs/extensions/reference/api/vpnProvider.md.txt)).


[power](https://developer.chrome.com/docs/extensions/reference/api/power.md.txt)
:

    Use the `browser.power` API to override the system's power management features.


[printerProvider](https://developer.chrome.com/docs/extensions/reference/api/printerProvider.md.txt)
:
    Chrome 44+ browser.\* since Chrome 148

    The `browser.printerProvider` API exposes events used by print manager to query printers controlled by extensions, to query their capabilities and to submit print jobs to these printers.


[printing](https://developer.chrome.com/docs/extensions/reference/api/printing.md.txt)
:
    Chrome 81+ browser.\* since Chrome 148 ChromeOS only

    Use the `chrome.printing` API to send print jobs to printers installed on Chromebook.


[printingMetrics](https://developer.chrome.com/docs/extensions/reference/api/printingMetrics.md.txt)
:
    Chrome 79+ browser.\* since Chrome 148 ChromeOS only [Requires policy](https://support.google.com/chrome/a/answer/9296680)

    Use the `chrome.printingMetrics` API to fetch data about printing usage.


[privacy](https://developer.chrome.com/docs/extensions/reference/api/privacy.md.txt)
:

    Use the `chrome.privacy` API to control usage of the features in Chrome that can affect a user's privacy. This API relies on the [ChromeSetting prototype of the type API](https://developer.chrome.com/docs/extensions/reference/types/#ChromeSetting) for getting and setting Chrome's configuration.


[processes](https://developer.chrome.com/docs/extensions/reference/api/processes.md.txt)
:
    Dev channel

    Use the `chrome.processes` API to interact with the browser's processes.


[proxy](https://developer.chrome.com/docs/extensions/reference/api/proxy.md.txt)
:

    Use the `browser.proxy` API to manage Chrome's proxy settings. This API relies on the [ChromeSetting prototype of the type API](https://developer.chrome.com/docs/extensions/reference/api/types.md.txt#type-ChromeSetting) for getting and setting the proxy configuration.


[publicSuffix](https://developer.chrome.com/docs/extensions/reference/api/publicSuffix.md.txt)
:
    Chrome 153+

    Use the `browser.publicSuffix` API to query the browser's Public Suffix List (PSL).


[readingList](https://developer.chrome.com/docs/extensions/reference/api/readingList.md.txt)
:
    Chrome 120+ browser.\* since Chrome 148 MV3+

    Use the `chrome.readingList` API to read from and modify the items in the [Reading List](https://support.google.com/chrome/answer/7343019).


[runtime](https://developer.chrome.com/docs/extensions/reference/api/runtime.md.txt)
:

    Use the `browser.runtime` API to retrieve the service worker, return details about the manifest, and listen for and respond to events in the extension lifecycle. You can also use this API to convert the relative path of URLs to fully-qualified URLs.


[scripting](https://developer.chrome.com/docs/extensions/reference/api/scripting.md.txt)
:
    Chrome 88+ browser.\* since Chrome 148 MV3+

    Use the `browser.scripting` API to execute script in different contexts.


[search](https://developer.chrome.com/docs/extensions/reference/api/search.md.txt)
:
    Chrome 87+ browser.\* since Chrome 148

    Use the `chrome.search` API to search via the default provider.


[sessions](https://developer.chrome.com/docs/extensions/reference/api/sessions.md.txt)
:

    Use the `chrome.sessions` API to query and restore tabs and windows from a browsing session.


[sidePanel](https://developer.chrome.com/docs/extensions/reference/api/sidePanel.md.txt)
:
    Chrome 114+ browser.\* since Chrome 148 MV3+

    Use the `chrome.sidePanel` API to host content in the browser's side panel alongside the main content of a webpage.


[storage](https://developer.chrome.com/docs/extensions/reference/api/storage.md.txt)
:

    Use the `browser.storage` API to store, retrieve, and track changes to user data.


[system.cpu](https://developer.chrome.com/docs/extensions/reference/api/system/cpu.md.txt)
:

    Use the `system.cpu` API to query CPU metadata.


[system.display](https://developer.chrome.com/docs/extensions/reference/api/system/display.md.txt)
:

    Use the `system.display` API to query display metadata.


[system.memory](https://developer.chrome.com/docs/extensions/reference/api/system/memory.md.txt)
:

    The `browser.system.memory` API.


[system.storage](https://developer.chrome.com/docs/extensions/reference/api/system/storage.md.txt)
:

    Use the `browser.system.storage` API to query storage device information and be notified when a removable storage device is attached and detached.


[systemLog](https://developer.chrome.com/docs/extensions/reference/api/systemLog.md.txt)
:
    Chrome 125+ browser.\* since Chrome 148 ChromeOS only [Requires policy](https://support.google.com/chrome/a/answer/9296680)

    Use the `chrome.systemLog` API to record Chrome system logs from extensions.


[tabCapture](https://developer.chrome.com/docs/extensions/reference/api/tabCapture.md.txt)
:

    Use the `chrome.tabCapture` API to interact with tab media streams.


[tabGroups](https://developer.chrome.com/docs/extensions/reference/api/tabGroups.md.txt)
:
    Chrome 89+ browser.\* since Chrome 148 MV3+

    Use the `chrome.tabGroups` API to interact with the browser's tab grouping system. You can use this API to modify and rearrange tab groups in the browser. To group and ungroup tabs, or to query what tabs are in groups, use the `chrome.tabs` API.


[tabs](https://developer.chrome.com/docs/extensions/reference/api/tabs.md.txt)
:

    Use the `chrome.tabs` API to interact with the browser's tab system. You can use this API to create, modify, and rearrange tabs in the browser.


[topSites](https://developer.chrome.com/docs/extensions/reference/api/topSites.md.txt)
:

    Use the `chrome.topSites` API to access the top sites (i.e. most visited sites) that are displayed on the new tab page. These do not include shortcuts customized by the user.


[tts](https://developer.chrome.com/docs/extensions/reference/api/tts.md.txt)
:

    Use the `chrome.tts` API to play synthesized text-to-speech (TTS). See also the related [`ttsEngine`](https://developer.chrome.com/docs/extensions/reference/api/ttsEngine.md.txt) API, which allows an extension to implement a speech engine.


[ttsEngine](https://developer.chrome.com/docs/extensions/reference/api/ttsEngine.md.txt)
:

    Use the `chrome.ttsEngine` API to implement a text-to-speech(TTS) engine using an extension. If your extension registers using this API, it will receive events containing an utterance to be spoken and other parameters when any extension or Chrome App uses the [`tts`](https://developer.chrome.com/docs/extensions/reference/api/tts.md.txt) API to generate speech. Your extension can then use any available web technology to synthesize and output the speech, and send events back to the calling function to report the status.


[types](https://developer.chrome.com/docs/extensions/reference/api/types.md.txt)
:

    The `browser.types` API contains type declarations for Chrome.


[userScripts](https://developer.chrome.com/docs/extensions/reference/api/userScripts.md.txt)
:
    Chrome 120+ browser.\* since Chrome 148 MV3+

    Use the `userScripts` API to execute user scripts in the User Scripts context.


[vpnProvider](https://developer.chrome.com/docs/extensions/reference/api/vpnProvider.md.txt)
:
    Chrome 43+ browser.\* since Chrome 148 ChromeOS only

    Use the `chrome.vpnProvider` API to implement a VPN client.


[webAuthenticationProxy](https://developer.chrome.com/docs/extensions/reference/api/webAuthenticationProxy.md.txt)
:
    Chrome 115+ browser.\* since Chrome 148 MV3+

    The `chrome.webAuthenticationProxy` API lets remote desktop software running on a remote host intercept Web Authentication API (WebAuthn) requests in order to handle them on a local client.


[webNavigation](https://developer.chrome.com/docs/extensions/reference/api/webNavigation.md.txt)
:

    Use the `chrome.webNavigation` API to receive notifications about the status of navigation requests in-flight.


[webRequest](https://developer.chrome.com/docs/extensions/reference/api/webRequest.md.txt)
:

    Use the `browser.webRequest` API to observe and analyze traffic and to intercept, block, or modify requests in-flight.


[windows](https://developer.chrome.com/docs/extensions/reference/api/windows.md.txt)
:

    Use the `chrome.windows` API to interact with browser windows. You can use this API to create, modify, and rearrange windows in the browser.