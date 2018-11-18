![Banner](https://favna.s-ul.eu/Jg9DabF4.png)

# Welcome to the Ribbon wiki!

***If you have questions/problems that are not addressed in this wiki, please come [join my server on Discord](https://favna.xyz/redirect/server)***

Feel free to ask questions!

&nbsp;

Want to know what commands Ribbon has? Check [[All Commands]]

Want to add Ribbon to your server? [Click Here](https://favna.xyz/redirect/ribbon)

---

# Authentication Keys

If you want to host your own instance of Ribbon's code you will need to add a `.env` file in the `src` folder. This file is read by [dotenv](https://www.npmjs.com/package/dotenv) and the variables are then accessed through NodeJS's `process.env`. The list below will show the minimal structure of the file. Ideally only `BOT_TOKEN` and `GOOGLE_API_KEY` are absolutely required, but I would recommend duplicating your bot token into `TEST_TOKEN` as well for easier running of the bot.

```coffee
BOT_TOKEN="Primary Bot Token" 
TEST_TOKEN="Duplicate of above or development bot token"
ISSUE_LOG_CHANNEL_ID="ID of a channel the bot can log its errors to"
RATELIMIT_LOG_CHANNEL_ID="ID of a channel the bot can log ratelimits to"
GOOGLE_API_KEY="API Key for Google Cloud Platform"
IMAGE_KEY="Image Search Engine key"
SEARCH_KEY="Search Engine Key"
OXR_API_KEY="OXR App ID"
MOVIEDB_API_KEY="TheMovieDB API Key"
STEAM_API_KEY="Steam API Key"
IGDB_API_KEY="IGDB API Key"
DISCORD_BOTS_API_KEY="Discordbots.org API Key"
SPOTIFY_ID="Spotify App ID"
SPOTIFY_SECRET="Spotify App Secret"
TIMEZONE_DB_API_KEY="Timezonedb API Key"
TWITCH_CLIENT_ID="Twitch Client ID"
OSU_API_KEY="OSU API Key"
DARK_SKY_API_KEY="API key for Darksky.com (weather command)"
RANDOM_ORG_API_KEY="Beta API key for Random.org JSON-RPC"
KITSU_ID="AWQO5J657S"
KITSU_KEY="NzYxODA5NmY0ODRjYTRmMzQ2YjMzNzNmZmFhNjY5ZGRmYjZlMzViN2VkZDIzMGUwYjM5ZjQ5NjAwZGI4ZTc5MHJlc3RyaWN0SW5kaWNlcz1wcm9kdWN0aW9uX21lZGlhJmZpbHRlcnM9Tk9UK2FnZVJhdGluZyUzQVIxOA=="
PUBG_API_KEY="key for https://developer.playbattlegrounds.com/apps?locale=en"
TRN_API_KEY="key for https://overwatchtracker.com/"
DEFAULT_VOLUME=3
MAX_LENGTH=10
MAX_SONGS=3
PAGINATED_ITEMS=5
PASSES=5
```