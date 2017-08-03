# Introduction
Thank you for choosing Viento! Viento, which is Spanish for 'wind,' is designed to move your files through the clouds with ease. This utility allows you to automatically copy files to and from local and remote directories, so all your files across your cloud services and on your local machines stay up-to-date! Here are just *some* examples of what Viento can do:
* Copy your music files from your Amazon Drive to Microsoft OneDrive every 2 hours.
* Sync your Google Photos with your desktop every 10 minutes.
* Backup your entire Microsoft OneDrive onto a local backup drive every 24 hours.
* Save your dotfiles to Google Drive every 8 hours.
* Keep Dropbox files up-to-date with Google Drive files.  

Feel free to browse around the wiki for more information by clicking the links located to the right. You can also [skip straight to installation and setup](Setup).
# History and Purpose
I made Viento because I own a chromebook and an Arch Linux desktop. I wanted to keep files synced between the devices and planned to use the Chromebook's built in Google Drive support to do this, however unfortunately their is no official Google Drive support for Linux (despite ChomeOS being based off of Linux). Some paid solutions existed, but I chose [Rclone](https://rclone.org/), a [FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software), [CLI](https://en.wikipedia.org/wiki/Command-line_interface) alternative. Rclone had the disadvantage of being fully manual, however; e.g. whenever I wanted to sync my files I would have to run an Rclone command. I wanted something automatic, akin to what Windows users enjoy with Google Drive support. I set out to automate Rclone in python, and Viento became my , CLI product and solution to my problem.  

Viento is my first major piece of software I've ever developed and so it is surely shipped with some imperfections. My goal is to actively support and develop this software for as long as necessary. If you find any bugs, please report it using the issues function of GitHub! I want to build Viento into a stable, useful piece of software that is tried and trusted among the community.

# Contributors
Author: [Tiger Sachse](https://github.com/tgsachse)  
Rclone Author: [Nick Craig-Wood](https://github.com/ncw)  
Rclone Contributors: [Listed here](https://rclone.org/authors/)

# Release Information
Version: [0.5.0-beta](Changes#0.5.0-beta)  
Initial Release: 7/13/2017  
Current Release: 8/01/2017  
License: [GNU GPLv3](License)