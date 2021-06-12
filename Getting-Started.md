# Create a Bot

To getting started with the Telegram Bot API, you need to create a Telegram Bot.<br>
You can do this <a href="https://core.telegram.org/bots/faq#how-do-i-create-a-bot">here</a>.<br>

# Implement the Bot API

Current version:
<p><img src="https://img.shields.io/github/v/release/JoshiCodes/TelegramBotAPI?include_prereleases&label=version"></p>
To implement the Project as Dependency in your Maven Project, you can downoad the lastest release <a href="https://github.com/JoshiCodes/TelegramBotAPI/releases/latest">here</a> or you can add the Dependency as an maven dependency. To do this, add the following:
```maven

    <repositories>
        ...
        <repository>
            <id>repo.joshi.codes</id>
            <name>Joshi.Codes Repo</name>
            <url>https://repo.joshi.codes</url>
        </repository>
        ...
    </repositories>

    <dependencies>
        ...
        <dependency>
            <groupId>de.joshizockt</groupId>
            <artifactId>TelegramBotAPI</artifactId>
            <version><latest version></version>
        </dependency>
        ...
    </dependencies>

```
You also need to add Pengrad's Telegram API. You can get these <a href="https://github.com/pengrad/java-telegram-bot-api">here</a>.

# Create the Bot Class

To use the API, you need a class wich extends the `TelegramAPI` class.
Then, in the constructor use the super constructor. The String argument is the Token you got from the BotFather.