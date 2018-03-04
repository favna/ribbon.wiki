Note: I am listing these commands assuming your server's prefix is set to `!`. If you changed it then use your prefix instead. If you forgot your prefix you can always use `@ribbon#2325 prefix`

Run any command by typing whatever commandPrefix you have set followed by the command. Ex: `!help`

You can get detailed information on each command by typing `!help CommandName` where you replace CommandName with whatever the name of the command is.

## Utility Commands

### `help`

_Description:_ `Displays a list of available commands, or detailed information for a specified command`<br>
_Aliases:_ `commands`<br>
_Usage:_ `help {command}`<br>
_Example:_ `help` or `help prefix`<br>
_Can only be used on a server:_ `no`<br>
_Extra Notes:_ Using `!help {SomeOtherCommand}` will output the detailed information on that other command. Detailed information is very similar to what you will find here.

### `prefix`

_Description:_ `Shows or sets the command prefix`<br>
_Usage:_ `prefix {New_Prefix}` or `prefix`<br>
_Example:_ `prefix !`, `prefix default` to reset, `prefix none` to wipe prefix<br>
_Can only be used on a server:_ `yes`<br>
_Adminstrator exclusive:_ `yes`<br>
_Extra Notes:_ Omitting `{New_Prefix}` will simply print your current one. Useful if you ever forget as you can also trigger this command by mentioning yourself followed by `prefix`

### `ping`

_Description:_ `Checks the bot's ping to the Discord server`<br>
_Usage:_ `ping`<br>
_Can only be used on a server:_ `no`<br>

## Fun Commands - Fun and Games to play with the bot

### `8ball`

_Description:_ `Roll a magic 8ball`<br>
_Aliases:_ `eightball`<br>
_Usage:_ `8ball {question}`<br>
_Example:_ `8ball is Favna a genius coder?`<br>
_Can only be used on a server:_ `no`<br>

### `coin`

_Description:_ `Flips a coin`<br>
_Aliases:_ `flip`<br>
_Usage:_ `coin`<br>
_Can only be used on a server:_ `no`<br>

### `copypasta`

_Description:_ `Sends one of the server's copypasta's to the chat. All pastas are stored in text format through the !copypastaadd command`<br>
_Aliases:_ `cp`, `pasta`<br>
_Usage:_ `copypasta {pasta_name}`<br>
_Example:_ `copypasta navy`<br>
_Can only be used on a server:_ `yes`<br>

### `copypastaadd`

_Description:_ `Saves a pasta to your server's copypastas for using with !copypasta`<br>
_Aliases:_ `cpadd`, `pastaadd`<br>
_Usage:_ `copypastaadd {pasta_name} {pasta_content}`<br>
_Example:_ `copypasta navy what the fuck did you just say to me ... (etc.)`<br>
_Can only be used on a server:_ `yes`<br>
_Extra Notes:_ It is possible to get pastas longer than 2000 characters, however due to restrictions set by Discord chat you'll have to request me to add your pasta manually on my server and this is not something I'll do infinitely so please request responsibly.

### `dice`

_Description:_ `Rolls X amount of die with Y amount of eyes`<br>
_Aliases:_ `xdicey`, `roll`, `dicey`, `die`<br>
_Usage:_ `dice {sides_on_die} {amount_of_rolls}`<br>
_Example:_ `dice 6 5`<br>
_Can only be used on a server:_ `no`<br>

### `fight`

_Description:_ `Pit two things against each other in a fight to the death`<br>
_Aliases:_ `combat`<br>
_Usage:_ `fight {fighterOne} {fighterTwo}`<br>
_Example:_ `fight Favna Chuck Norris`<br>
_Can only be used on a server:_ `no`<br>

### `rps`

_Description:_ `Play Rock Paper Scissors against random.org randomization`<br>
_Aliases:_ `rockpaperscissors`<br>
_Usage:_ `rps {hand}`<br>
_Example:_ `rps rock`<br>
_Can only be used on a server:_ `no`<br>

### `strawpoll`

_Description:_ `Create a strawpoll of questions`<br>
_Aliases:_ `straw`, `poll`<br>
_Usage:_ `poll {Title} {Option1|Option2|.... OptionX}`<br>
_Example:_ `strawpoll "Best Anime Waifu?" "Pyrrha Nikos|Asuna Sakura"`<br>
_Can only be used on a server:_ `no`<br>
_Extra Notes:_ Recommend to wrap each argument in " " so you can use spaces!

## Info commands - Get Information on various things

### `activity`

_Description:_ `Gets the activity (presence) data from a member`<br>
_Aliases:_ `act`, `presence`, `richpresence`<br>
_Usage:_ `activity {member name or ID}`<br>
_Example_: `activity Favna`<br>
_Can only be used on a server:_ `yes`

### `avatar`

_Description:_ `Gets the avatar from a user`<br>
_Aliases:_ `ava`<br>
_Usage:_ `avatar {member name or ID} {image size (optional)}`<br>
_Example_: `avatar Favna 2048`<br>
_Can only be used on a server:_ `yes`

### `discordbots`

_Description:_ `Gets the stats from a Discord Bot on DiscordBotList`<br>
_Aliases:_ `dbapi`, `db`<br>
_Usage:_ `discordbots {discord Bot ID}`<br>
_Example_: `discordbots 376520643862331396`<br>
_Can only be used on a server:_ `no`

### `oxr`

_Description:_ `Currency converter - makes use of ISO 4217 standard currency codes`<br>
_Aliases:_ `money,` `rate`, `convert`<br>
_Usage:_ `oxr {amount} {currency_1} {currency_2}`<br>
_Example:_ `oxr 50 USD EUR`<br>
_Can only be used on a server:_ `no`<br>

### `server`

_Description:_ `Gets information about the current server`<br>
_Aliases:_ `serverinfo`, `sinfo`<br>
_Usage:_ `server {serverName ID (partial or full)}`<br>
_Example_: `server Ribbon`<br>
_Can only be used on a server:_ `yes`

### `stats`

_Description:_ `Gets statistics about Ribbon`<br>
_Aliases:_ `botinfo`, `info`<br>
_Usage:_ `stats`<br>
_Can only be used on a server:_ `no`

### `time`

_Description:_ `Gets the time in any given city`<br>
_Aliases:_ `citytime`<br>
_Usage:_ `time CityName`, `time London`<br>
_Can only be used on a server:_ `no`

### `userinfo`

_Description:_ `See discord info about any member`<br>
_Aliases:_ `user`, `uinfo`<br>
_Usage:_ `uinfo {member}`<br>
_Example_: `userinfo Favna`<br>
_Can only be used on a server:_ `yes`

### `weather`

_Description:_ `Get the weather information from a city`<br>
_Aliases:_ `temp`<br>
_Usage:_ `weather {city}`<br>
_Example_: `weather Amsterdam`<br>
_Can only be used on a server:_ `no`

## Link Commands - Quick Website Links

### `docs`

_Description:_ `Gets info from something in the DJS docs`<br>
_Aliases:_ `djsguide`, `guide`, `djs`<br>
_Usage:_ `docs {Thing to find in DJS docs} {DJS docs version}`<br>
_Example:_ `docs ClientUser`<br>
_Can only be used on a server:_ `no`<br>

### `invite`

_Description:_ `Gives you invitation links`<br>
_Aliases:_ `inv`, `links`, `shill`<br>
_Usage:_ `invite`<br>
_Can only be used on a server:_ `no`<br>

### `qrgen`

_Description:_ `Generates a QR code from a given string`<br>
_Aliases:_ `qr`<br>
_Usage:_ `qrgen {url}`<br>
_Example:_ `qrgen https://github.com/Favna/Ribbon/`<br>
_Can only be used on a server:_ `no`<br>

## Misc Commands - Commands that cannot be categorized elsewhere

### `math`

_Description:_ `Calculate anything`<br>
_Aliases:_ `calc`<br>
_Usage:_ `math {equation to solve}`<br>
_Example:_ `math -10 - abs(-3) + 2^5`<br>
_Can only be used on a server:_ `no`<br>
_Extra Notes:_ For a reference on how to format the equation see [the documentation here](https://www.npmjs.com/package/scalc)


### `randomhex`

_Description:_ `Generate a random hexadecimal color`<br>
_Aliases:_ `randhex`, `rhex`, `randomcolor`, `randcol`<br>
_Example:_ `randomhex`<br>
_Can only be used on a server:_ `no`<br>

### `say`

_Description:_ `Deletes and then repeats your message`<br>
_Aliases:_ `sayd`, `repeat`<br>
_Usage:_ `say {message}`<br>
_Example:_ `say Favna is a great coder!`<br>
_Can only be used on a server:_ `no`<br>

### `saywut`

_Description:_ `Bust the last "say" user`<br>
_Aliases:_ `saywot`, `saywat`<br>
_Usage:_ `saywut`<br>
_Can only be used on a server:_ `no`<br>

### `zalgo`

_Description:_ `F*ck up text using Zalgo`<br>
_Usage:_ `zalgo {message}`<br>
_Example:_ `zalgo HE COMES`<br>
_Can only be used on a server:_ `no`<br>

## Moderation - Moderate your server

### `addrole`

_Description:_ `Adds a role to a member`<br>
_Aliases:_ `newrole`, `ar`<br>
_Usage:_ `addrole {member} {role}`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission to manage roles

### `announce`

_Description:_ `Make an announcement in the news channel`<br>
_Aliases:_ `news`<br>
_Usage:_ `announce {message}`<br>
_Example:_ `announce John Appleseed reads the news`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator<br>
_Extra Notes:_ Requires the server to have a channel named either "news" or "announcements"

### `ban`

_Description:_ `Bans a member from the server`<br>
_Aliases:_ `b`, `banana`<br>
_Usage:_ `ban {member} {reason}`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission to ban members

### `defaultrole`

_Description:_ `Set a default role the bot will assign to any members joining after this command`<br>
_Aliases:_ `defrole`<br>
_Usage:_ `defaultrole {Role name or ID}`<br>
_Example:_ `defaultrole Member`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `deletecommandmessages`

_Description:_ `Configure whether the bot should delete command messages`<br>
_Aliases:_ `dcm`<br>
_Usage:_ `deletecommandmessages {option}`<br>
_Example:_ `deletecommandmessages enable`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `delrole`

_Description:_ `Deletes a role from a member`<br>
_Aliases:_ `delrole`, `dr`, `remrole`, `removerole`<br>
_Usage:_ `delrole {member} {role}`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission to manage roles

### `kick`

_Description:_ `Kicks a member from the server`<br>
_Aliases:_ `k`<br>
_Usage:_ `kick {member} {reason}`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission to kick members

### `listwarn`

_Description:_ `Lists the warning points given to a member`<br>
_Aliases:_ `reqwarn`, `lw`, `rw`<br>
_Usage:_ `listwarn {member}`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `lockdown`

_Description:_ `Locks the current channel to just staff`<br>
_Aliases:_ `lock`, `ld`<br>
_Usage:_ `lockdown`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `memberlogs`

_Description:_ `Toggle member logs in the member-logs (or by you configured with setmemberlogs) channel`<br>
_Aliases:_ `tml`, `togglemember`<br>
_Usage:_ `memberlogs {option}`<br>
_Example:_ `memberlogs enable`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `modlogs`

_Description:_ `Toggle mod logs in the mod-logs (or by you configured with setmodlogs) channel`<br>
_Aliases:_ `togglemod`<br>
_Usage:_ `modlogs {option}`<br>
_Example:_ `modlogs enable`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `nickall`

_Description:_ `Modify the nickname for all guildmembers`<br>
_Aliases:_ `na`, `massnick`, `nickmass`, `allnick`<br>
_Usage:_ `nickall {[prefix/append/clear] new_nickname}`<br>
_Example:_ `nickall AverageJoe`, `nickall prefix ༼ つ ◕_◕ ༽つ`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission to manage nicknames<br>
_Extra Notes:_ Assign, remove, prefix/append with a nickname to all members. Use `clear` as argument to remove the nickname, `prefix` to add a prefix to every member (takes their current nickname if they have one or their username if they do not), `append` to do the same but append it instead of prefix.

### `nickname`

_Description:_ `Assigns a nickname to a member. Use "clear" to remove the nickname`<br>
_Aliases:_ `nick`<br>
_Usage:_ `nickname {member} {nickname}`<br>
_Example:_ `nickname favna pyrrha nikos`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission to manage nicknames

### `purge`

_Description:_ `Purge a certain amount of messages (between 1 and 99)`<br>
_Aliases:_ `prune`, `delete`<br>
_Usage:_ `purge {amount_of_messages}`<br>
_Example:_ `purge 5`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission to manage messages

### `setmemberlogs`

_Description:_ `Set the memberlogs channel used for logging member logs (such as people joining and leaving). Ensure to enable memberlogs with the "memberlogs" command.`<br>
_Aliases:_ `setmember`<br>
_Usage:_ `setmemberlogs {channel ID or channel Name (partial or full)}`<br>
_Example:_ `setmemberlogs member-logs`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `setmodlogs`

_Description:_ `Set the modlogs channel used for logging mod commands. Ensure to enable modlogs with the "modlogs" command.`<br>
_Aliases:_ `setmod`<br>
_Usage:_ `setmodlogs {channel ID or channel Name (partial or full)}`<br>
_Example:_ `setmodlogs mod-logs`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `softban`

_Description:_ `Kicks a member while also purging messages from the last 24 hours`<br>
_Aliases:_ `sb`, `sban`<br>
_Usage:_ `softban {member} {reason}`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission to ban members

### `unlock`

_Description:_ `Unlocks the current channel`<br>
_Aliases:_ `delock`, `ul`<br>
_Usage:_ `unlock`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `warn`

_Description:_ `Warn a member with a specified amount of points`<br>
_Aliases:_ `warning`<br>
_Usage:_ `warn {member} {points} {reason}`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

## Music Commands - Jam out to music 

### `defaultvolume`

_Description:_ `Shows or sets the default volume level`<br>
_Aliases:_ `defvol`<br>
_Usage:_ `defaultvolume {volume} or defaultvolume default`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `maxlength`

_Description:_ `Shows or sets the max song length`<br>
_Aliases:_ `max-duration`, `max-song-length`, `max-song-duration`<br>
_Usage:_ `maxlength {[minutes|"default"]}`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `maxsongs`

_Description:_ `Shows or sets the max songs per user`<br>
_Aliases:_ `songcap`, `songmax`, `maxsong`<br>
_Usage:_ `maxsongs {[amount|"default"]}`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ Can only be used if you have the permission administrator

### `pause`

_Description:_ `Pauses the currently playing song`<br>
_Aliases:_ `shh`, `shhh`, `shhhh`, `shhhhh`, `hush`, `halt`<br>
_Usage:_ `pause`<br>
_Can only be used on a server:_ `yes` <br>

### `play`

_Description:_ `Adds a song to the queue`<br>
_Aliases:_ `add`, `enqueue`, `start`, `join`<br>
_Usage:_ `play {youtube video to play}`<br>
_Can only be used on a server:_ `yes` <br>

### `queue`

_Description:_ `Lists the queued songs`<br>
_Aliases:_ `songs`, `song-list`, `list`, `listqueue`<br>
_Usage:_ `queue {page number}`<br>
_Can only be used on a server:_ `yes` <br>

### `resume`

_Description:_ `Resumes the currently playing song`<br>
_Aliases:_ `go`, `continue`, `ale`, `loss`, `res`<br>
_Usage:_ `resume`<br>
_Can only be used on a server:_ `yes` <br>

### `save`

_Description:_ `Saves the queued songs for later`<br>
_Aliases:_ `save-songs`, `save-song-list`, `ss`, `savequeue`<br>
_Usage:_ `save`<br>
_Can only be used on a server:_ `yes` <br>

### `skip`

_Description:_ `Skips the song that is currently playing`<br>
_Usage:_ `skip`<br>
_Can only be used on a server:_ `yes` <br>

### `status`

_Description:_ `Shows the current status of the music`<br>
_Aliases:_ `song`, `playing`, `current-song`, `now-playing`<br>
_Usage:_ `status`<br>
_Can only be used on a server:_ `yes` <br>


### `stop`

_Description:_ `Stops the music, wipes the queue and disconnects the bot from the voice channel`<br>
_Aliases:_ `kill`, `stfu`, `quit`, `leave`, `disconnect`<br>
_Usage:_ `stop`<br>
_Can only be used on a server:_ `yes` <br>

### `volume`

_Description:_ `Changes the volume`<br>
_Aliases:_ `set-volume`, `set-vol`, `vol`<br>
_Usage:_ `volume`, `volume 7`, `volume up`, `volume down`<br>
_Can only be used on a server:_ `yes` <br>
_Extra Notes:_ The volume level ranges from 0-10. You may specify "up" or "down" to modify the volume level by 2.

## NSFW Commands - Find NSFW content ( ͡° ͜ʖ ͡°)<br>
> ***NSFW COMMANDS CAN ONLY BE USED IN CHANNELS PROPERLY MARKED AS NSFW IN ITS SETTINGS. PLEASE DO NOT USE THIS COMMAND TO LOOK UP ILLEGAL PORNOGRAPHY SUCH AS BUT NOT LIMITED TO CHILD PORN***

### `e621`

_Description:_ `Find NSFW content on e621`<br>
_Aliases:_ `eee`<br>
_Usage:_ `e621 {NSFW Query}`<br>
_Example:_ `e621 Pyrrha_Nikos`<br>
_Can only be used on a server:_ `yes`<br>

### `gelbooru`

_Description:_ `Find NSFW content on gelbooru`<br>
_Aliases:_ `gel`, `booru`<br>
_Usage:_ `gelbooru {NSFW Query}`<br>
_Example:_ `gelbooru Pyrrha_Nikos`<br>
_Can only be used on a server:_ `yes`<br>

### `paheal`

_Description:_ `Find NSFW content on paheal`<br>
_Aliases:_ `pa`, `heal`<br>
_Usage:_ `paheal {NSFW Query}`<br>
_Example:_ `paheal Pyrrha_Nikos`<br>
_Can only be used on a server:_ `yes`<br>

### `porngifs`

_Description:_ `Find pornograpy gifs on Pornhub`<br>
_Aliases:_ `gifs`, `nsfwgifs`<br>
_Usage:_ `porngifs {pornography query}`<br>
_Example:_ `porngifs babe`<br>
_Can only be used on a server:_ `yes`<br>

### `pornvids`

_Description:_ `Find pornograpy videos on Pornhub`<br>
_Aliases:_ `porn`, `nsfwvids`<br>
_Usage:_ `pornvids {pornography query}`<br>
_Example:_ `pornvids babe`<br>
_Can only be used on a server:_ `yes`<br>

### `rule34`

_Description:_ `Find NSFW content on rule34`<br>
_Aliases:_ `r34`<br>
_Usage:_ `rule34 {NSFW Query}`<br>
_Example:_ `rule34 Pyrrha_Nikos`<br>
_Can only be used on a server:_ `yes`<br>

## Owner Commands - Owner only commands

### `dbpost`

_Description:_ `Post current server count to Discord Bots List`<br>
_Usage:_ `dbpost`<br>
_Can only be used on a server:_ `no`<br>

## PokéDex Commands - Get information from the PokéDex

### `ability`

_Description:_ `Get the info on a Pokémon ability`<br>
_Aliases:_ `abilities`, `abi`<br>
_Usage:_ `ability {ability name}`<br>
_Example:_ `ability Multiscale`<br>
_Can only be used on a server:_ `no`<br>

### `dex`

_Description:_ `Get the info on a Pokémon`<br>
_Aliases:_ `pokedex`, `dexfind`<br>
_Usage:_ `dex {Pokemon Name}`<br>
_Example:_ `dex Dragonite`<br>
_Can only be used on a server:_ `no`<br>

### `flavor`

_Description:_ `Get all the available dex entries for a Pokémon`<br>
_Aliases:_ `flavors`, `dexdata`, `dexentries`, `dextext`, `dextex`, `dexter`<br>
_Usage:_ `flavor {Pokemon Name}`<br>
_Example:_ `flavor Dragonite`<br>
_Can only be used on a server:_ `no`<br>

### `item`

_Description:_ `Get the info on an item in Pokémon`<br>
_Aliases:_ `it`, `bag`<br>
_Usage:_ `item {Item Name}`<br>
_Example:_ `item Life Orb`<br>
_Can only be used on a server:_ `no`<br>

### `move`

_Description:_ `Get the info on a Pokémon move`<br>
_Aliases:_ `attack`<br>
_Usage:_ `move {Pokémon Move Name}`<br>
_Example:_ `move Dragon Dance`<br>
_Can only be used on a server:_ `no`<br>

### `type`

_Description:_ `Get type matchup for a given type or type combination`<br>
_Aliases:_ `attack`<br>
_Usage:_ `type {type1} {type2}` (the {type2} part is optional)<br>
_Example:_ `type Dragon Flying`<br>
_Can only be used on a server:_ `no`<br>

## Search Commands - Search the web

### `anime`

_Description:_ `Finds anime on MyAnimeList`<br>
_Aliases:_ `ani`, `mal`<br>
_Usage:_ `anime {anime_name}`<br>
_Example:_ `anime Pokemon`<br>
_Can only be used on a server:_ `no`

### `cydia`

_Description:_ `Finds info on a Cydia package`<br>
_Aliases:_ `cy`<br>
_Usage:_ `cydia {packageName}`<br>
_Example:_ `cydia anemone`<br>
_Can only be used on a server:_ `no`

### `define`

_Description:_ `Gets the definition on a word on glosbe`<br>
_Aliases:_ `def`<br>
_Usage:_ `define {word}`<br>
_Example:_ `define pixel`<br>
_Can only be used on a server:_ `no`

### `games`

_Description:_ `Finds info on a game on IGDB (IndieGamesDoneBad)`<br>
_Aliases:_ `game`, `moby`, `igdb`<br>
_Usage:_ `games {gameName}`<br>
_Example:_ `games Tales of Berseria`<br>
_Can only be used on a server:_ `no`

### `google`

_Description:_ `Finds anything on google`<br>
_Aliases:_ `search`, `g`<br>
_Usage:_ `google {searchQuery}`<br>
_Example:_ `google Pyrrha Nikos`<br>
_Can only be used on a server:_ `no`<br>

### `image`

_Description:_ `Finds an image through google`<br>
_Aliases:_ `img`, `i`<br>
_Usage:_ `image {imageQuery}`<br>
_Example:_ `image Pyrrha Nikos`<br>
_Can only be used on a server:_ `no`<br>

### `lmgtfy`

_Description:_ `Produce a lmgtfy (let me google that for you) URL`<br>
_Aliases:_ `dumb`<br>
_Usage:_ `lmgtfy {query}`<br>
_Example:_ `lmgtfy is it legal to kill an ant???`<br>
_Can only be used on a server:_ `no`<br>

### `manga`

_Description:_ `Finds manga on MyAnimeList`<br>
_Aliases:_ `cartoon`, `man`<br>
_Usage:_ `manga {manga_name}`<br>
_Example:_ `manga Pokemon`<br>
_Can only be used on a server:_ `no`

### `steam`

_Description:_ `Finds a game on Steam`<br>
_Aliases:_ `valve`<br>
_Usage:_ `steam {steamGameName}`<br>
_Example:_ `steam Tales of Berseria`<br>
_Can only be used on a server:_ `no`<br>

### `tmdb`

_Description:_ `Finds movies and TV shows on TheMovieDB`<br>
_Aliases:_ `movie`<br>
_Usage:_ `tmdb {movie/tv show name}`<br>
_Example:_ `tmdb Ocean's Eleven 2001`<br>
_Can only be used on a server:_ `no`<br>

### `urban`

_Description:_ `Find definitions on urban dictionary`<br>
_Aliases:_ `ub`, `ud`<br>
_Usage:_ `urban {word}`<br>
_Example:_ `urban ugt`<br>
_Can only be used on a server:_ `no`<br>

### `youtube`

_Description:_ `Find videos on youtube`<br>
_Aliases:_ `yt`, `tube`, `yts`<br>
_Usage:_ `youtube {videoName}`<br>
_Example:_ `youtube RWBY Volume 5`<br>
_Can only be used on a server:_ `no`<br>

## Command Management Commands

### `groups`

_Description:_ `List all command groups`<br>
_Aliases:_ `list-groups`, `show-groups`, `showgroups`<br>
_Usage:_ `groups`<br>
_Can only be used on a server:_ `yes`<br>

### `enable`

_Description:_ `Enables a command or command group`<br>
_Aliases:_ `enable-command`, `cmd-on,`, `command-on`, `enablecommand`, `cmdon`, `commandon`<br>
_Usage:_ `enable {Name/ID (partial or whole) of a command or command group}`<br>
_Example:_ `enable util`<br>
_Can only be used on a server:_ `yes`<br>

### `disable`

_Description:_ `Disables a command or command group`<br>
_Aliases:_ `disable-command`, `cmd-off,`, `command-off`, `disablecommand`, `cmdoff`, `commandoff`<br>
_Usage:_ `disable {Name/ID (partial or whole) of a command or command group}`<br>
_Example:_ `disable util`<br>
_Can only be used on a server:_ `yes`<br>

### `reload`

_Description:_ `Reloads a command or command group`<br>
_Aliases:_ `reload-command`, `reloadcommand`<br>
_Usage:_ `reload {Name/ID (partial or whole) of a command or command group}`<br>
_Example:_ `reload util`<br>
_Can only be used on a server:_ `yes`<br>

### `load`

_Description:_ `Loads a new command`<br>
_Aliases:_ `load-command`, `loadcommand`<br>
_Usage:_ `load {commandGroup}:{commandMemberName}`<br>
_Example:_ `load search:github`<br>
_Can only be used on a server:_ `yes`<br>

### `unload`

_Description:_ `Unloads a command`<br>
_Aliases:_ `unload-command`, `unloadcommand`<br>
_Usage:_ `unload {Name/ID (partial or whole) of a command or command group}`<br>
_Example:_ `unload google`<br>
_Can only be used on a server:_ `yes`<br>