***Note: This page has been migrated here from it's counterpart at Discord-Self-Bot after its shutdown. It is not actively maintained as Ribbon is not tailored to be self-hosted. However for those who are interested in self-hosting Ribbon this page can get you started on this section.***

# IGDB API key

In order to use the `$games` command you will need an IGDB API key.

Follow these steps to obtain this key:

## Preparing

1. Open the `auth.json` file in the `src` folder of the bot's code in a text editor of choice (Recommended [VS Code](https://code.visualstudio.com/download) or [Notepad++](https://notepad-plus-plus.org/download/v7.5.1.html))

2. Open a webbrowser

## Getting an IGDB API key

1. Go to the [IGDB API Website](https://api.igdb.com/)

2. Click the orange button `Start Building`

3. Select the free option by clicking `Get Started` at the free card

4. Fill out the required information or authenticate with GitHub

![example](https://favna.s-ul.eu/OsqhljKy.png)

5. Click the `Sign up` button

6. Check your email for the verification email that IGDB will sent you

7. Follow the verification link in the email

8. Sign in to the resulting page

9. At the right side you'll see a box titled `credentials` and in there a line starting with `Key`. Copy this key.

![key](https://favna.s-ul.eu/W12Tb0Jk.png)

10. Paste your API key at the `igdbAPIKey` in the `auth.json` file

**After this the games command will work**