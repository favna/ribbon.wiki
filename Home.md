![Banner](https://favna.s-ul.eu/Jg9DabF4.png)

# Welcome to the Ribbon wiki!

***If you have questions/problems that are not addressed in this wiki, please come join the dedicated server on Discord: https://discord.gg/zdt5yQt***

Feel free to ask questions!

&nbsp;

Want to know what commands Ribbon has? Check [[All Commands]]

Want to add Ribbon to your server? [Click Here](https://discord.now.sh/376520643862331396?p8)

---

# Authentication Keys

If you want to host your own instance of Ribbon's code you will need to add a `.env` file in the `src` folder. This file is read by [dotenv](https://www.npmjs.com/package/dotenv) and the variables are then accessed through NodeJS's `process.env`. The list below will show the minimal structure of the file. Ideally only `ribbontoken` and `googleapikey` are absolutely required, but I would recommend duplicating your bot token into `stripetoken` as well for easier running of the bot.

```coffee
ribbontoken="Primary Bot Token" 
bowtoken="Duplicate of above or development bot token"
ribbonlogchannel="ID of a channel the bot can log its errors to"
googleapikey="API Key for Google Cloud Platform"
imagekey="Image Search Engine key"
searchkey="Search Engine Key"
oxrkey="OXR App ID"
moviedbkey="TheMovieDB API Key"
steamkey="Steam API Key"
discordbotskey="Discordbots.org API Key"
spotifyid="Spotify App ID"
spotifysecret="Spotify App Secret"
timezonedbkey="Timezonedb API Key"
twitchclientid="Twitch Client ID"
osukey="OSU API Key"
darkskykey="API key for Darksky.com (weather command)"
randomkey="Beta API key for Random.org JSON-RPC"
kitsuid="AWQO5J657S"
kitsukey="NzYxODA5NmY0ODRjYTRmMzQ2YjMzNzNmZmFhNjY5ZGRmYjZlMzViN2VkZDIzMGUwYjM5ZjQ5NjAwZGI4ZTc5MHJlc3RyaWN0SW5kaWNlcz1wcm9kdWN0aW9uX21lZGlhJmZpbHRlcnM9Tk9UK2FnZVJhdGluZyUzQVIxOA=="
pubgkey="key for https://developer.playbattlegrounds.com/apps?locale=en"
trnkey="key for https://overwatchtracker.com/"
IGDB_API_KEY="IGDB API Key"
DEFAULT_VOLUME=3
MAX_LENGTH=10
MAX_SONGS=3
PAGINATED_ITEMS=5
PASSES=5
```