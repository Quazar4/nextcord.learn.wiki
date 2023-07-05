
### In basic.py we:

1) Declare the intents variable and set them to either default or all. Intents can also be enabled individually as shown below with intents.typing. For more information refer to the documentation: https://docs.nextcord.dev/en/stable/intents.html

2) Initialize the commands.Bot() class to a variable with a command prefix (>) and intents

3) Add an event (on_ready) to display a message when the bot is logged in

4) Create a command that greets the user who uses the command

5) Run the bot, replace TOKEN with your actual token set in the discord developer portal

### In advance.py we:

1) Subclass commands.Bot() in a class called NewBot()

2) Prefix and intents are defined as the required arguments in the NewBot class in the __init__() method

3) super().__init__() inherits the commands.Bot() class with the necessary arguments: prefix and intents

4) intents is defined and the instance of the NewBot() class is created which takes 2 arguments: prefix (as a string) and intents

5) The bot fetches the token from the .env file and is run, .env files are secure and can only be accessed by the creator to ensure privacy