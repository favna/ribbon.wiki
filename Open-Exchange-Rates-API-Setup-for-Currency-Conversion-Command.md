***Note: This page has been migrated here from it's counterpart at Discord-Self-Bot after its shutdown. It is not actively maintained as Ribbon is not tailored to be self-hosted. However for those who are interested in self-hosting Ribbon this page can get you started on this section.***

# OpenExchangeRates API

In order to use the $money command you will need a OpenExchangeRates API key. This guide assumes that you have not created an OXR account before.

Follow these steps to obtain this key:

## Preparing

1. Open the `auth.json` file in the `src` folder of the bot's code in a text editor of choice (Recommended [VS Code](https://code.visualstudio.com/download) or [Notepad++](https://notepad-plus-plus.org/download/v7.5.1.html))

2. Open a webbrowser

## Getting the OXR API key

1. Go to Forever Free Plan sign up page on the [Open Exchange Rates website](https://openexchangerates.org/signup/free)

2. Fill out the required information and create your acccount

3. Verify your email account

4. Click `Grab your App ID`

6. Copy your App ID by clicking the copy icon right of the box

7. Paste this ID at `oxrAppID` in the `auth.json` file

**After this Money conversion command will work!**