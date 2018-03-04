***Note: This page has been migrated here from it's counterpart at Discord-Self-Bot after its shutdown. It is not actively maintained as Ribbon is not tailored to be self-hosted. However for those who are interested in self-hosting Ribbon this page can get you started on this section.***

# TheMovieDB API

In order to use the $tmdb command you will need a MovieDatabase API key. This guide assumes that you have not created a TheMovieDatabase account before.

Follow these steps to obtain this key:

## Preparing

1. Open the `auth.json` file in the `src` folder of the bot's code in a text editor of choice (Recommended [VS Code](https://code.visualstudio.com/download) or [Notepad++](https://notepad-plus-plus.org/download/v7.5.1.html))

2. Open a webbrowser

## Getting the TMDB API key

1. Go to the sign up page for [TheMovieDatabase](https://www.themoviedb.org/account/signup?language=en)

2. Fill out the required information

3. Verify your email account and log in to your account

4. Click on your profile icon in the top right corner under `Support` then click `Settings`

5. In the right menu click `API`

6. Under `Request an API key` click `click here`

7. Select the `Developer` option

8. Agree to the terms of service

9. Fill out the request data with the following or something close to it. Please note that all information is required and they ask your personal information for legal reasons.

| Field Name                                                               | Field Value                                                                                                                              |
|--------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Type of Use                                                              | Personal                                                                                                                                 |
| Application Name                                                         | Discord Bot                                                                                                                              |
| Application URL                                                          | https://www.github.com/Favna/discord-self-bot                                                                                            |
| Application Summary                                                      | This API key will be used for my bot on the Discord chatting application                                                                 |
| First Name                                                               | Your first name                                                                                                                          |
| Last Name                                                                | Your last name                                                                                                                           |
| Email Address                                                            | Should be filled in from signing up                                                                                                      |
| Phone Number                                                             | {Fill in your phone number. Make sure you add country codes if you live outside of The United States of America}                         |
| Address 1                                                                | Fill out your street and house number here                                                                                               |
| Address 2                                                                | Can be left blank or fill in your second address                                                                                         |
| City                                                                     | Fill in your city                                                                                                                        |
| State                                                                    | If you do not live in The United States of America fill in your country province here or leave it blank if your country has no provinces |
| Zip Code                                                                 | Fill in your home zip code                                                                                                               |
| Country                                                                  | Select your country from the dropdown menu                                                                                               |

10. Submit your request

11. Copy your API Key (v3 Auth)

12. Paste this key at the `TheMovieDBV3ApiKey` in the `auth.json` file

**After this TheMovieDatabase look up command will work!**