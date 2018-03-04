***Note: This page has been migrated here from it's counterpart at Discord-Self-Bot after its shutdown. It is not actively maintained as Ribbon is not tailored to be self-hosted. However for those who are interested in self-hosting Ribbon this page can get you started on this section.***

# Process Manager 2 - Advanced, production process manager for Node.js

[![PM2Logo](https://raw.githubusercontent.com/pm2-hive/pm2-hive.github.io/6aacedb6e023cc494c66864c9963c4446b58d64e/images/pm2-logo-update.png)](http://pm2.keymetrics.io/)

&nbsp;

## What is Process Manager 2 (PM2)

PM2 is a CLI process manager for Node.JS. It offers features such as reloading a process for a 0-second-downtime, gracefully shutting processes down, monitoring running processes and setting up a "start with operating system" (be that Windows, Linux or Mac) so your processes start when you boot your system.

## What does PM2 look like?

Example of the processes being monitored with the `pm2 monit` command:

![pm2monit](http://pm2.keymetrics.io/images/pm2-monit.png)

Example of the processes being listed with the `pm2 list` command:

![pm2list](http://pm2.keymetrics.io/images/pm2-list.png)

## PM2 - Getting Started

### Installing PM2

1. Open a terminal window

2. type this command:

```
yarn global add pm2@latest
```
Note: On linux and MacOS you may have to add `sudo`

3. This will install PM2 in your global npm folder and make all its commands available to you

### Starting your first script

1. Open a terminal window

2. Navigate to the folder of your NodeJS process (i.e. in the case of the my selfbot that will be the `src` folder)

3. Start your process with the command `pm2 start <process_file>`. For example for the selfbot:

```
pm2 start app.js
```

#### Additional notes

`pm2 start` can take some optional arguments, but only 2 of them are really applicable in most cases. If you are interested in the full list of options you can [check out PM2's documentation here](http://pm2.keymetrics.io/docs/usage/)

1. The `--name` argument: Using the `--name` string argument you can pass a specific name that you want your application to show up ass when listing it with `pm2 list` or `pm2 monit`. An example is:

```
pm2 start app.js --name selfbot
```

2. The `--watch` argument: Using hte `--watch` boolean argument you can tell pm2 to automatically restart the process if it detects a file being changed in the process folder. It is defaulted to `false`. An example is:

```
pm2 start app.js --name selfbot --watch
```

## Setting up booting with operating system

Booting up with operating system is probably the most useful feature that PM2 can offer. This way you will be ensured that your processes are always launched when rebooting, after a power outage or simply when booting up your PC. PM2 Startup varies strongly between Windows and Linus or MacOS so I will split the tutorial in 2 parts here.

### Windows

1. Install pm2-windows-service as npm package through the commands `yarn global add pm2-windows-service`

2. Installing and Uninstalling the service

> TIP: Run these from an administrative command prompt to avoid getting hit with a bunch of UAC dialogues

* Installing: `pm2-service-install [-n <service name>]`

* Uninstalling: `pm2-service-uninstall`

3. To store the processes to restore use the following command:

```
pm2 save
```


### Linux / MacOS

For Linux / MacOS you require to have a supported distribution, which is one of the following:

* Ubuntu >= 16, CentOS >= 7, Arch, Debian >= 7
* Ubuntu <= 14
* Darwin, MacOSx
* Gentoo Linux, Arch Linux
* FreeBSD
* Centos 6, Amazon Linux

If you have a distribution as listed above you can continue to set up pm2 startup using the following steps:

1. To get the automatically-configured startup script for your machine you need to type this command:

```
# Detect available init system, generate configuration and enable startup system
pm2 startup
```

Or if you want to manually specify your machine select one of the options with the command:

```
pm2 startup [ubuntu | ubuntu14 | ubuntu12 | centos | centos6 | arch | oracle | amazon | macos | darwin | freesd | systemd | systemv | upstart | launchd | rcd | openrc]
```

2. The output of this command can be a recommendation of the line to copy/paste with all environment variables and options configured for you. 

**Example:**

```
[PM2] You have to run this command as root. Execute the following command:
      sudo su -c "env PATH=$PATH:/home/unitech/.nvm/versions/node/v4.3/bin pm2 startup <distribution> -u <user> --hp <home-path>
```

3. Saving current process list. Once you started all the applications you want to manage, you can save the list across expected/unexpected server restart by typing this command:

```
pm2 save
```

## Removing start with operating system

### Windows:

### Linux / MacOS:

To disable the startup system simply type the following command:

```pm2 unstartup```
