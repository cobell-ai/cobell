# Respond to a DingDong notification: screen reference

Request an AI response when a Notification Sender event matches the selected source and filters.

## Open this screen

**Desktop:** Routine → Create → DingDong notification → AI response, or DingDong Settings → DingDong Notification Hook → Add.

**Mobile:** Shortcuts → Routine → Create → AI response/DingDong notification.

## Controls

| Control or area | Behavior |
|---|---|
| Chat room / Response DingDong | Selects the responding target. |
| Responder DingDong in this room (mobile: Current room responder) / Select notification sources | Chooses notifications from this responder in this room or the senders and sources you select. |
| Add notification source / Delete source | Adds Chat, Flow or All activity selectors or removes a selector. |
| Title / content filters | Optional contains filters; blank matches any applicable title/content. |
| Prompt | Instructions for the automatic response. |
| Response context | Room main and a new top-level thread are always available. The original thread and its child are also available for self in this room or when all sources are Chat sources that explicitly select only this room. |
| Trigger mode / Run location | Always, connected normal desktop or connected normal mobile. |
| Save / Cancel | Saves the rule or abandons editing. |
| Enabled / Edit / Delete | Pauses, resumes, changes or removes a saved rule. |

## Conditions and results

Select notification sources requires at least one saved selector. If a source change makes a thread destination unavailable, the editor switches to Chat room main. Source DingDong and responding DingDong are separate choices.

These notifications come from Cobell's Notification Sender. Other Android apps' alerts use Mobile notification hooks instead.

[Choose notification sources](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/features/routines-notifications/notification-sources.md).

## Related guides

[How to complete this task](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/features/routines-notifications/dingdong-hook.md) · [Routines and notifications index](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/ui/routines-notifications/README.md)

Reviewed on 2026-12-05. UI labels use the English app language.
