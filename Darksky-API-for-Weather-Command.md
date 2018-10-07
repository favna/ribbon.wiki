***Note: This page has been migrated here from it's counterpart at Discord-Self-Bot after its shutdown. It is not actively maintained as Ribbon is not tailored to be self-hosted. However for those who are interested in self-hosting Ribbon this page can get you started on this section.***

# Darksky API

In order to use the `weather` command you will need a Darksky API key and a Google API key. This guide assumes that you have not created a Darksky account before, however it will not address Google API key as that can be found on its own page: [[Google API Setup]]

Follow these steps to obtain this key:

## Preparing

1. Open the `.env` file in the `src` folder of the bot's code in a text editor of choice (Recommended [VS Code](https://code.visualstudio.com/download) or [Notepad++](https://notepad-plus-plus.org/download/v7.5.1.html))

2. Open a webbrowser

## Getting the Darksky API key

1. Go to [Darksky API](https://darksky.net/dev/register) and create a new account

2. Fill out the required information and create your acccount

3. Verify your email account

4. Go to your [Account Overview](https://darksky.net/dev/account)

6. Copy your "Secret Key"

7. Paste this ID at `darkskykey` in the `.env` file

8. If your bot is currently running then restart it

**If you also set up Google API key then the Weather command will now work!**