" SLACK-BOT " 

This project is a Slack Bot built using the Slack Bolt framework in Python.
It is connected to Slack through Socket Mode and responds to both predefined commands and AI-powered queries.

The bot replies to simple keywords such as hello, ping, thanks, give me a tip, and bye. It also sends a welcome message whenever a new member joins a channel.

For general questions that don’t match any keyword, the bot integrates with the Gemini API to provide intelligent, conversational responses.

All credentials like SLACK_BOT_TOKEN, SLACK_APP_TOKEN, and GEMINI_API_KEY are stored securely in a .env file. The project uses python-dotenv to load these into the app.

Error handling has been added to avoid infinite loops and manage API failures gracefully. The bot runs continuously using SocketModeHandler, making it reliable for Slack interactions in real time.
