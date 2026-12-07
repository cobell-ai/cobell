# Open a local or shared app

## Open a chat share

1. Use normal sign-in and open the chat where the app is shared.
2. Select the Apps grid icon in the chat header. Refresh if necessary, then choose the app. You can also open Apps from desktop navigation or mobile Shortcuts and select a room share.
3. Use the app in its viewer. Access depends on current chat participation, the operator's settings and app/plan availability.
4. To keep the connection while returning to Cobell, use desktop Minimize or mobile Back. Restore from the floating desktop chip or mobile Apps → Open connections.
5. To end the connection, use desktop Close or mobile Close connection.

App viewing on iOS requires iOS 17 or later. The embedded macOS viewer requires macOS 14 or later. App data is stored per chat. On desktop, **Open in Chrome** uses separate saved data from the built-in viewer.

When you open a chat share, the host app can receive the browser’s User-Agent alongside signed share context containing your Cobell user ID and chat. The host can use them to infer which browser or operating system your account used. The [Operate screen](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/ui/app-share/operate.md) shows participant connection state, last connection and traffic. It has no browser or OS field.

If the app owner enables DingDong access for that chat share, use [Viewer permission](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/ui/app-share/viewer.md) to grant a specific DingDong access. Even with **Read only**, the DingDong may receive your device’s registered name and operating system when it checks the viewer’s connection. It may mention them in a chat reply.

A temporary pause or hold can retain the page while access is suspended. If the status says Connection ended or the host changed, open the app again to establish a new connection. Check the displayed reason before retrying. Agent sign-in cannot view shared apps, including its own locally hosted apps.

## Open your own folder on this device

Sign in normally and select your app in Apps. If its KnowledgeBox folder is linked to this device, choose **Run**. This works before enabling a chat share.

## Clear an app’s saved data

Open the app details in **Apps**, then choose **Reset app data** from the menu and confirm. This works for owned and shared apps. The reset closes this app’s connections on this device and clears its local site data. On desktop, it clears both built-in viewer and Chrome data for that app. Reopen the app to start with fresh data.

[Screen controls](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/ui/app-share/viewer.md) · [App Share index](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/features/app-share/README.md)

Reviewed: 2026-11-25.
