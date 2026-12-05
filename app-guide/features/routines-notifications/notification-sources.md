# Choose DingDong notification sources

## Select a source

1. Open Add notification source in a DingDong-notification hook.
2. Choose a type:
   - Chat: select an owned DingDong, then check specific rooms or choose **All other chat rooms**. A selected room includes the main chat and all threads.
   - Flow: select a Flow, all or selected nodes, and optionally an assigned DingDong filter.
   - All activity: select the DingDong whose chat and assigned Flow-node notifications should match.
3. Add the selector. Repeat for other sources if needed.
4. Remove unwanted selectors with Delete source.
5. Save the whole hook.

## Completion and recovery

Any matching source can trigger the hook, subject to its text filters and execution condition. With All nodes off, select at least one node. No filter accepts any assigned DingDong within the chosen Flow/node scope.

If catalogs or nodes fail to load, leave the selector, reload the corresponding source data and reopen it. If an assigned DingDong is no longer available, select another or No filter. For an AI response, use the current-room responder for its own notifications alone. To include other owned DingDongs in the same room, add each sender and explicitly check that room. All other chat rooms and All activity exclude the response room’s chat notifications.

## Related guides

[Screen controls and locations](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/ui/routines-notifications/notification-sources.md) · [Routines and notifications index](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/features/routines-notifications/README.md)

Reviewed on 2026-12-05. UI labels use the English app language.
