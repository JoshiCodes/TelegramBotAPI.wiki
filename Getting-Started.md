# Create a Bot

To getting started with the Telegram Bot API, you need to create a Telegram Bot.<br>
You can do this <a href="https://core.telegram.org/bots/faq#how-do-i-create-a-bot">here</a>.<br>

# Implement the Bot API

Currently, the only Method to use the API is to download the latest release file <a>here</a> and add it to your Project.<br>
In the Future i will add the API to a maven repository.<br>
You also need to add Pengrad's Telegram API. You can get these <a href="https://github.com/pengrad/java-telegram-bot-api">here</a>.

# Create the Bot Class

To use the API, you need a class wich extends the `TelegramAPI` class.
Then, in the constructor use the super constructor. The String argument is the Token you got from the BotFather.