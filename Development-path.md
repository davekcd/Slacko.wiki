Slack uses a protocol of theirs call Real-Time Messaging for, you guessed it, messaging in real-time.

The first goal of the bot would be to connect to a channel, using RTM, and listen to messages that are sent to the channel. There is a python slackbot which is a good projec to base this off of, call [limbo](https://github.com/llimllib/limbo).

It's architecture is a little fragile and lacking but serves as a good starting point. However, because we're writing in a rather different language, both syntactically and paradigmatically, there's only so far we can go in using that bot for inspiration.

The first few things you'd need to get the bot up and receiving message would be:

1. get bot API keys from your Slack account
2. use these to connect to the RTM server
3. list all channels
4. join a channel
5. listen to message broadcast to said channel
