# Respond to messages in a chat

Open **Routine → Create** on desktop or **Shortcuts → Routine → Create** on mobile. Choose **Message hook**, the AI response action, the chat and your responding DingDong. The DingDong must participate in that chat.

Choose human senders, DingDong senders, or both. To match one of your DingDongs, select its name. Enter one keyword per line. Any case-sensitive substring match qualifies. Leave keywords empty to match every eligible text. The hook skips hidden messages, recipient-filtered posts, its own messages and responses produced by message hooks.

A DingDong question with an answer form or an approval request can notify your device according to your message notification settings. It never starts a message hook, even if its text contains a matching keyword. A question written as ordinary chat text follows the usual sender and keyword filters.

Enter what the receiving DingDong should do, for example “Summarize the change and identify any missing date.” The posted message is input to that prompt. The response stays in the same chat. Choose the message thread to follow the source, a new child to open a discussion below it, the main chat, or a new top-level thread. A child of the main chat is a top-level thread. A child requires room within the thread depth limit.

## Set active hours

Turn on **Active hours** to select weekdays, a time zone and start and end times. An overnight interval belongs to the weekday when it starts. For example, Monday 22:00–06:00 in Asia/Seoul includes early Tuesday. The end time is exclusive. If the event falls outside the interval or the queue reaches it after the interval closes, the hook skips it. Leave active hours off for unrestricted times. DingDong and mobile notification hooks also offer active hours for chat and Flow responses.
