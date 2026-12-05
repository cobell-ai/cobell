# Respond to a DingDong notification

## Configure the response

1. Create a DingDong-notification AI-response rule and select its room and responder.
2. For its own notifications in this room, choose the current-room responder. To choose senders or combine sources, choose **Select notification sources** and add each source.
3. Enter optional title/content filters and the response prompt.
4. Choose the response destination. **Notification source thread** and **New child of the notification thread** are available for the current-room responder or when every source is a Chat source that explicitly selects only the response room. For other configurations, choose the main chat or a new top-level thread in the response room.
5. Choose the normal-session execution condition, save and confirm the rule is enabled.

## Select notification sources

Add **Chat** for each owned sender. To receive from a DingDong in the response room, check that room explicitly, including when the sender is the responder. **All other chat rooms** and **All activity** skip chat notifications from the response room. **Flow** can select nodes and filter by assigned DingDong. See [notification source selection](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/features/routines-notifications/notification-sources.md).

## Completion and recovery

Blank filters match all applicable text. Inspect the originating notification's trigger history to see recorded targets and conditions, then inspect the destination chat for the result. If creation needs verification, refresh/retry verification before creating another rule.

## Related guides

[Screen controls and locations](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/ui/routines-notifications/dingdong-hook.md) · [Routines and notifications index](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/features/routines-notifications/README.md)

[Hand off work between DingDongs](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/use-cases/dingdong-handoff.md)

Reviewed on 2026-12-05. UI labels use the English app language.
