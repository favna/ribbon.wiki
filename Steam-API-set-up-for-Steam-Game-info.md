***Note: This page has been migrated here from it's counterpart at Discord-Self-Bot after its shutdown. It is not actively maintained as Ribbon is not tailored to be self-hosted. However for those who are interested in self-hosting Ribbon this page can get you started on this section.***

# Steam API key

In order to use the `$steam` command you will need a Steam API key.

Follow these steps to obtain this key:

## Preparing

1. Open the `auth.json` file in the `src` folder of the bot's code in a text editor of choice (Recommended [VS Code](https://code.visualstudio.com/download) or [Notepad++](https://notepad-plus-plus.org/download/v7.5.1.html))

2. Open a webbrowser

3. Own a Steam account

## Getting a Steam API key

1. Go to the [Steam store webpage by going here](https://store.steampowered.com/) and log in at the top right

2. Go the Steam Community page to create a Steam API key, [click here to go there](https://steamcommunity.com/dev/apikey)

3. In the field for `Domain Name` write `Discord Self Bot`

4. Agree to the Steam Web API Terms of Use

See this image:

![Steam API setup](https://favna.s-ul.eu/imwJGE4H.png)

5. Click `Register` to get your API key

6. Paste your API key at the `steamAPIKey` in the `auth.json` file

**After this the Steam command will work**