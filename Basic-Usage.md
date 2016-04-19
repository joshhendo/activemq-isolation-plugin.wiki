# What it does
This plugin allows for system wide locking to be done at a message level. The locks are determined automatically based on a message definition file.

The locks are around "logical entities", such as a user. For example, you could define multiple messages that perform an action on a user_id. You can specify in your message definition file that particular messages require a lock on user_id, and this plugin will attempt to obtain all required locks when a message is sent to a queue, otherwise it will reject the message.