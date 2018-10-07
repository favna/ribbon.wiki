_**PLEASE NOTE: I DO NOT RECOMMEND SELF HOSTING RIBBON AND IT IS LIKELY THAT THESE INSTRUCTIONS BECOME OUTDATED THROUGH TIME. THIS ALSO ONLY COVERS A BASIC SET UP AS I EXPECT ANYONE WANTING TO SELF HOST RIBBON TO BE A WELL VERSED BOT HOST!!**_

_**SECOND NOTE: These instructions have been ported from my [Discord-Self-Bot project]() and aim to help users set up any dependencies for self hosting.**_


# Instructions

## Required software to run this bot

If you already have all of the software mentioned here you can skip this section!

* [NodeJS version =>8.0 <=11.0](https://nodejs.org/en/download/)

  * When installing make sure `Add to PATH` is enabled

  * It is recommended to install to the default location

  * The bot does not run with NodeJS versions lower than 8.0. If you are running any lower version please update.

* [Git](https://git-scm.com/downloads)

  * When installing make sure [this](https://imgur.com/ZXEpGtH) is selected on Windows
  * And a bit later in the installation make sure you select [this](https://favna.s-ul.eu/tDWEJ0pC.png) option as well

* A good code or text editor able to open the files that this bot uses (Recommended [VS Code](https://code.visualstudio.com/download) or [Notepad++](https://notepad-plus-plus.org/download/v7.5.1.html))

* On MacOS you should also install [Xcode](https://developer.apple.com/xcode/download/), you can get it from the app store. Once installed you should open Xcode and then in the menu bar navigate to Xcode -> Preferences -> Downloads then install `Command Line Tools`

### Highly recommended options to enable

* On MacOS press the hotkey `command + shift + .` to enable viewing hidden files

* On Ubuntu press the hotkey `control + H` to enable viewing hidden files

* On Windows open your file explorer and in the Ribbon g to "View" then check the boxes for "File Name Extensions" and "Hidden Items". You can also achieve this with the sequential shortkey keys of `Alt -> V -> H -> H` and `Alt -> V -> H -> F`. Otherwise, this GIF shows the process:

![filenamextensions](https://favna.s-ul.eu/pbuJB2vw.gif)

## Setting up dependencies

Now we're getting into the actual downloading and installation of the bot.

1. _**Lets start by confirming that NodeJS and NPM installed correctly.**_

   * Open a command prompt / terminal and run the commands `node --version` and `npm --v`. These commands should return a version between 8.0 and 8.9.9 (so lower than 9.0) for Node and 5.3.0 or higher for npm, depending on when you followed this guide. If you have the correct version installed continue, otherwise please ensure you had the "Current" version selected on the NodeJS download site.

2. __***Installing yarn***__

   *It is highly recommended to use yarn to manage all node packages as it is much more efficient and much faster than npm, while achieving the exact same goal and using the exact same registry.*

To install yarn open a terminal and run the following command: 

```sh
npm i -g yarn
```

On Linux and MacOS you may have to run it with superuser:

```sh
sudo npm i -g yarn
```

If you cannot get yarn installed through these means please refer to the yarn installation documentation for alternative methods: https://yarnpkg.com/en/docs/install

3. __***Setting up build tools and dependencies for compiling various packages***__

    *The process for this step depends heavily on your operating system. Please follow the section that applies to yours.*

* **Windows**: Open an administrative ***powershell*** (***not command prompt***) and run this command:

    ```sh
    npm i -g windows-build-tools node-gyp node-pre-gyp
    ```
  - Download GTK through one of these URLs: [Win32](http://ftp.gnome.org/pub/GNOME/binaries/win32/gtk+/2.24/gtk+-bundle_2.24.10-20120208_win32.zip) or [Win64](http://ftp.gnome.org/pub/GNOME/binaries/win64/gtk+/2.22/gtk+-bundle_2.22.1-20101229_win64.zip), respectively whether you have a 32 or 64 bits NodeJS installation

  - Unzip the GTK zip to `C:\GTK` (you'll have to create that folder). It is extremely important that it in exactly this folder!

  - Download libjpeg-turbo, again choose the version that matches your NodeJS version: [Win32](https://sourceforge.net/projects/libjpeg-turbo/files/1.5.3/libjpeg-turbo-1.5.3-vc.exe/download) or [Win64](https://sourceforge.net/projects/libjpeg-turbo/files/1.5.3/libjpeg-turbo-1.5.3-vc64.exe/download)

  - Install libjpeg-turbo to the default location (`C:\libjpeg-turbo` or `C:\libjpeg-turbo64`)

* **Ubuntu**: Open a terminal window and run these command:

  ```sh
  sudo apt-get update && sudo apt-get install -y libcairo2-dev libjpeg-dev libpango1.0-dev libgif-dev build-essential g++
  ```

  ```sh
  sudo npm i -g node-gyp node-pre-gyp
  ```

* **MacOS**: Open a terminal window and run this command:

  - First lets install homebrew, the missing package manager for MacOS and the thing that makes our life much easier

    ```sh
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ```

  - Next we need some build dependencies, we can install these using Homebrew

    ```sh
    brew install pkg-config cairo libpng jpeg giflib
    ```

  - lastly this command

    ```sh
    sudo npm i -g node-gyp node-pre-gyp
    ```

4. ***Cloning (aka Downloading) the bot***

   * The recommended way to get the bot source code is by cloning the repository. Navigate to a folder where you can consistently access the bot and run this command:

```sh
git clone https://github.com/Favna/Discord-Self-Bot
```

5. __***Setting up node packages***__

   * This bot makes use of various node packages. Node packages are kind of like programming libraries and DiscordJS and DiscordJS-Commando. To install all the required packages for this bot enter the folder you got in step 3 and run `yarn install`

   * If after `yarn install` you get an error related to sqlite please make sure of the following

      * That python is installed and set in the PATH

      * That you followed all the steps above and had no errors

      * You can ignore any peer dependencies warnings. These are normal and happen because the selfbot doesn't need these optional features of Discord.JS

      * Join the server and ask for support

   * If `yarn install` gives any errors please first try reading the error message and googling on it before panicking!!

## Setting up the authentication keys file (.env)

1. Create a file named `.env` in the `src` folder. This means **NOTHING before the `.`**! On Linux / MacOS use `touch .env` in a terminal, on Windows use `echo $null >> .env` in CMD / Powershell

2. Copy the template data from [The authentication keys section](https://github.com/Favna/Ribbon/wiki#authentication-keys)

3. Fill in any other details. `ribbontoken`, `ribbonlogchannel` are a must and `googleapikey`, `searchkey` and `imagekey` are very strongly recommended.

# Starting the bot

Once you have followed all these instructions you can start the bot very easily. Simply run `yarn start` in a terminal in the folder of the bot. A consistent way to always keep the bot running with the "pm2". For instructions on how to use this tool see [[Managing NodeJS processes with pm2]].

# Troubleshooting

It may be required to also install Python 3:

* [Python 3.6.5 +](https://www.python.org/downloads/release/python-365/)

   * Grab x86-64 or x86 depending on whether you have a 64 or 32 bit system respectively. [See this image](https://favna.s-ul.eu/OgOGxr1I.png)

   * When installing, [make sure to select "Add to PATH" on Windows](https://favna.s-ul.eu/CdY9Wgd4.png).

* On MacOS if you have trouble with `yarn install` you may need to verify that you have Xcode and Command Line Tools available. If you are running an older version of MacOS (not High Sierra or whatever is most recent at time of reading) and can absolutely not upgrade for whatever reason please see this article on how to install the Command Line Tools manually. This however is on you as you really should update your OS and install Xcode! https://apple.stackexchange.com/questions/75684/installing-xcode-via-command-line