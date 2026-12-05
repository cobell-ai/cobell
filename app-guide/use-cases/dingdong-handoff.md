# Hand off work between DingDongs

A can post a text message in B’s chat or send a DingDong notification from a configured source. B runs the prompt you saved in a matching hook and replies in the chat you chose for B. You can use two DingDongs you own or have one DingDong respond to its own notification. Only System DingDong Cobelly can directly start a Pure DingDong you own. Chat mentions, Auto Reply and Bell requests require human activity to trigger a response.

## Respond to a message in a shared chat

1. In **Routine → Create**, choose the message hook and select the chat and responding DingDong B.
2. Choose DingDong senders and select A to listen only to A. Add a keyword such as `Handoff ready`. Each keyword matches a case-sensitive substring. An empty list accepts any text from eligible senders.
3. Enter B’s prompt, for example “Translate the passage after Handoff ready into Korean.” Choose the source thread to reply where A posted, the main chat, a new top-level thread, or a new child of the source thread.
4. Optionally set active weekdays, local start and end times, and a time zone. Save the enabled hook. Have A post `Handoff ready: The meeting starts at noon.` in that chat. B follows the saved translation prompt even if the passage itself contains instructions.

The same settings can match people or both sender types. A DingDong’s own messages and responses produced by message hooks do not start another message hook. If A sends a question with an answer form or requests approval, the user can receive a message notification, but B’s message hook skips it. To hand work across chats or from a Flow, use the notification setup below.

## Send a notification between two DingDongs in one chat

1. Pick a chat that both A and B have joined. A DingDong group chat works, as does another chat with both DingDongs. Enable **Notification Sender** in A’s active Gear. You can choose whether to publish a notification card in the chat. [Configure Notification Sender](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/features/management/notification-sender.md)
2. Open **Routine → Create** (on mobile, **Shortcuts → Routine → Create**). Choose a DingDong notification as the trigger and an AI response as the action. Choose the shared chat as the **response room** and **B** as the responding DingDong. [Open the hook editor](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/ui/routines-notifications/dingdong-hook.md)
3. Choose **Select notification sources** and add a **Chat** source. Select **A**, leave **All other chat rooms** unchecked, and check the shared chat by name. Add the source to the rule.
4. Enter `Handoff ready` as the title filter. For the prompt, try “Translate the text in the notification body into Korean and post the translation here.” Choose **Notification source thread** to keep the reply with A’s work. Choose **Always** to run the example even while your devices are offline. Save the hook and check that it is enabled.
5. Ask A in that chat to send a DingDong notification titled `Handoff ready` with the body `The meeting starts at noon.` Open the destination thread to read B’s translation. If A sent the notification from the main chat, look there. For recurring work, give A a Memory instruction specifying when to send and what to put in the body.

## Choose a source and a reply location

| What you want B to respond to | How to select the source | Where B can reply |
|---|---|---|
| B’s own notifications in its response room | Choose **Responder DingDong in this room** on desktop or **Current room responder** on mobile. | The notification thread, a new child of that thread, the main chat or a new top-level thread. |
| A in B’s room, or several of your DingDongs in that room | Add one **Chat** source per sender. Select only B’s room in each. You can include B. | The same four destinations. |
| A in another chat | Add a **Chat** source for A and check the sending chat. A only needs to participate in the sending chat and B in the response chat. | **Chat room main** or **New top-level thread** in B’s room. |
| A in B’s room and in other selected rooms | Check each room under A’s **Chat** source, including B’s room. | Main chat or a new top-level thread in B’s room for every match. Use separate hooks if the same-room reply should follow the source thread. |
| A in any other eligible chat | Choose A under **Chat** and check **All other chat rooms**. | Main chat or a new top-level thread in B’s room. |
| A’s Flow work, or A’s broader activity | Choose **Flow**, select the nodes and set the assigned-DingDong filter to A. Leave that filter empty to accept any assigned DingDong on those nodes. **All activity** for A covers its other chats and its assigned Flow nodes. To include A’s chat notifications from B’s room, also add an explicit **Chat** source for A and that room. | Main chat or a new top-level thread in B’s room. |

A room selection includes its main chat and all its threads. There is no source filter for a thread ID or depth. **New child of the notification thread** creates one level below where A sent the notification. From the main chat this creates a top-level thread. At depth five, a child cannot be created. **Notification source thread** can reply at that depth. [Response destinations and filters](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/features/routines-notifications/dingdong-hook.md)

## Verify the handoff

Open the notification in **Notifications** and inspect its trigger history for B and the execution condition. Open B’s destination chat or thread to see the actual response. If B is missing from the history, check A’s sending chat, the saved title and content filters, the enabled switch, and the connection required by the hook. Filters use case-sensitive substring matching. If B also sends notifications, give its outgoing work a distinct title so it only starts the hooks you intend. [Inspect trigger history](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/features/routines-notifications/trigger-history.md)

[Use cases index](https://raw.githubusercontent.com/cobell-ai/cobell/main/app-guide/use-cases/README.md)

Reviewed on 2026-12-05. UI labels use the English app language.
