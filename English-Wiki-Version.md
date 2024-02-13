## Welcome to the Bloodhound_Telegram_Bot Wiki!

* **Image search bot for Telegram**

This repository contains code for a Telegram bot that allows the user to perform various types of image searches. The bot uses several APIs to perform image searches and presents the results to the user in a convenient format.

* **Dependencies**

_telebot:_ Library for interacting with the Telegram API.

_requests:_ Used to make HTTP requests to the API.

_config:_ File with configuration data (API tokens).

* **Main functions**

1. Search for Royalty Free images:

The bot uses the Pixabay API to search for unrestricted images.

2. Search Google Reverse Images:

Implements an image search based on a submitted photo using the Google Reverse Image Search API.

3. Search Yandex Reverse Images:

Implements an image search based on a sent photo using the Yandex Reverse Image Search API.

* **Teams**

_/help:_ Displays information about available commands and functions of the bot.

_/start:_ Starts the bot and displays a start message with buttons for selecting a command.

* **Message processing**

_/freebhsearch:_ Runs an image search on Pixabay based on a user's text query.

_/ultimatebhsearch:_ Runs a Google Reverse Images search based on the user's submitted photo.

_/yandexbhsearch:_ Launches a Yandex Reverse Images search based on the user’s submitted photo.

* **User Interface**

The user can interact with the bot both through text commands and through buttons with search options provided.

* **Extensions (ultimate_search.py, yandex_search.py, free_search.py)**
These files contain functions for performing image searches using the corresponding APIs. Each file contains the functions:

1. perform_google_reverse_image_search(photo_url):

Performs a Google Reverse Images search.

2. perform_yandex_reverse_image_search(photo_url):

Performs a Yandex Reverse Images search.

3. perform_pixabay_search(query):

Searches for images on Pixabay using a text query.

* **Configuration (config.py)**

This file stores configuration data such as tokens for Telegram, Pixabay API and SerpApi.

* **Instructions for use**

1. Install the required libraries using pip install -r requirements.txt.

2. Fill the config.py configuration file with the tokens of your Telegram bot, Pixabay API and SerpApi.

3. Run main.py to initialize the bot.

## Now the Telegram bot is ready to use for image search!