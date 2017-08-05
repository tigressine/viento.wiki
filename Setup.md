Follow these instructions exactly and in order if you want to program to function properly. Feel free to [leave feedback](https://github.com/tgsachse/viento/issues) or [make suggestions](https://github.com/tgsachse/viento/issues) on making the setup process easier/faster.

# Installation
**Arch Linux:**  
Viento can be found in the AUR by following [this link](https://aur.archlinux.org/packages/viento-git/)! To install, make sure you've read through the Arch Linux [wiki page](https://wiki.archlinux.org/index.php/Arch_User_Repository#Installing_packages) on how to install packages from the AUR. You'll need to have the [```base-devel```](https://www.archlinux.org/groups/x86_64/base-devel/) group installed (for tools like [```git```](https://wiki.archlinux.org/index.php/Git) and [```makepkg```](https://wiki.archlinux.org/index.php/makepkg)). In short, run these commands inside a directory in your home folder where you'd like to save your AUR files (such as *~/AUR*):
```
$ sudo pacman -S base-devel
$ git clone https://aur.archlinux.org/viento-git.git
$ cd viento-git
$ makepkg -si
```
Next, [proceed to Rclone setup](Setup#rclone-setup).  

**(Soon) PIP:**  
I plan to add PIP support by 0.7.0-beta. Hopefully PIP installation will cover any Linux users who are using other distributions that I don't *yet* have plans to cover.  

**(Soon) Fedora:**  
I plan to add Fedora support by 0.7.0-beta. At this time, give manual installation a shot!

**(Soon) Ubuntu:**  
I plan to add Ubuntu support by 0.7.0-beta. At this time, give manual installation a shot!  

**Manual Installation:**  
Only install this way if I have not yet added support for your distribution and you cannot install through pip. Before you start, make sure you have [*Python 3.6*](https://www.python.org/downloads/), [*termcolor*](https://pypi.python.org/pypi/termcolor), and [*Rclone*](https://rclone.org/downloads/) properly installed. I highly recommend installing these through your distribution's package manager rather than trying to manually install them.

To begin, change to a directory where you'd like to download the setup files (like *~/tmp*) and then execute these commands:
```
$ git clone https://github.com/tgsachse/viento.git
$ cd viento
```
Now you have all the necessary files in a directory named *viento*. To grant execute permissions to all *.py* files:
```
$ chmod +x viento viento_daemon.py viento_setup.py viento_utils.py
```
Next you will move the 4 included *.py* files to their final location. The first file, named *viento* with no file extension, must be moved to */usr/bin*. The remaining 3 files, *viento_daemon.py*, *viento_setup.py*, and *viento_utils.py* all have to be sent to your Python install's *site-packages* folder. Execute the following commands to move everything (these use *site-packages*'s default location, however this location could be different for you if you have a weird python setup:
```
$ sudo mv viento /usr/bin
$ sudo mv viento_daemon.py /usr/lib/python3.6/site-packages
$ sudo mv viento_setup.py /usr/lib/python3.6/site-packages
$ sudo mv viento_utils.py /usr/lib/python3.6/site-packages
```
Feel free to delete the *viento* directory that you made when you ran the *git clone* command. Next, [proceed to Rclone setup](Setup#rclone-setup).  

# Rclone Setup
To [setup Rclone](https://rclone.org/docs/#configure) you must run:  
```  
$ rclone setup  
```  
and create a 'remote' specific to the cloud storage system you wish to use with Viento (you can do this multiple times for multiple cloud storage systems). When you run the setup an interactive prompt will appear in your terminal to help you set up a remote. The requirements are different for each remote so click the link below for the cloud storage system you wish to setup:  
* [Google Drive](https://rclone.org/drive/)  
* [Amazon S3](https://rclone.org/s3/)  
* [Swift / Rackspace Cloudfiles / Memset Memstore](https://rclone.org/swift/)  
* [Dropbox](https://rclone.org/dropbox/)  
* [Google Cloud Storage](https://rclone.org/googlecloudstorage/)  
* [Local filesystem](https://rclone.org/local/)  
* [Amazon Drive](https://rclone.org/amazonclouddrive/)  
* [Backblaze B2](https://rclone.org/b2/)  
* [Hubic](https://rclone.org/hubic/)  
* [Microsoft OneDrive](https://rclone.org/onedrive/)  
* [Yandex Disk](https://rclone.org/yandex/)  
* [SFTP](https://rclone.org/sftp/)  
* [FTP](https://rclone.org/ftp/)  
* [HTTP](https://rclone.org/http/)  
* [Crypt](https://rclone.org/crypt/)  

All of these examples provided on the rclone site produce a 'remote' named 'remote', however the remote can be named anything you'd like. You'll probably want to keep it's name short and sweet for display purposes in Viento's logs and the Viento setup utility. For example, I named my Google Drive remote 'gd'.  

Finally, [proceed to Viento setup](Setup#viento-setup).  

# Viento Setup
NOTE: Viento does not work with remote directories if Rclone has not been set up with at least 1 remote. Follow the process as laid out in [Rclone Setup](Setup#rclone-setup) above or else you won't be able to send files to remote directories.  
You can interact with Viento from the command line, using the following syntax:
```
$ viento [command]
```
Currently, Viento has 10 commands. They are as follows:
* **setup** - Runs the Viento Setup Utility to configure Viento.  
* **start** - Start an instance of the Viento daemon.  
* **stop** - Stops the daemon.  
* **enable** - Enables the daemon to run at startup.  
* **disable** - Disables the daemon from running at startup.  
* **status** - Prints the status of the daemon to the screen.  
* **version** - Prints Viento version information.  
* **force** - Starts an interactive prompt to force a specific draft to transfer files.  
* **stats** - Shows some fun statistics!  
* **help** - Lists these commands.  

To setup Viento for the first time or make changes, run:
```
$ viento setup
```
An interactive window will appear that accepts single-letter commands. There are 8 setup commands and they are as follows:  
* **h** (help) - Displays a list of commands  
* **n** (new) - Creates a new draft.  
* **r** (remove) - Removes a specific draft.  
* **e** (edit) - Edits a specific draft.  
* **l** (list) - Lists all drafts.  
* **w** (write) - Writes changes to file and signals the daemon to reload its configuration.  
* **c** (clear) - Clears all changes since last write.  
* **q** (quit) - Quits the setup utility.  

Viento uses 'drafts' to determine what files/directories to transfer, where, and when. A draft has 4 parts: its *source*, *destination*, *interval*, and *method*.
* The *source* and *destination* are the paths for the files/directories that you wish to transfer with Viento. **These must be absolute paths** (e.g. *~/Documents* is invalid. Use */home/tgsachse/Documents* instead).  
* The *interval* is the desired amount of time, in minutes, between each transfer attempt.
* The *method* is the type of Rclone transfer for the draft. 3 types are supported: [sync](https://rclone.org/commands/rclone_sync/), [copy](https://rclone.org/commands/rclone_copy/), and [move](https://rclone.org/commands/rclone_move/). 
    * 'Sync' makes the *destination* and the *source* identical, modifying only the *destination*. Files in the destination that no longer exist in *source* will be deleted.
    * 'Copy' duplicates new files from the *source* to the *destination*. Files deleted from *source* are not deleted in *destination* using this *method*.
    * 'Move' transfers files from *source* to *destination*. Files are afterwards removed from *source*.

To make a new draft, you'll enter the ```n``` command and then fill out the form asking for the draft's constituent parts. For this example my source will be */home/tgsachse/Backup Documents* and my destination will be a Google Drive folder named *Backup Docs*. The name I gave to my Google Drive remote that I created during Rclone setup is *gd*, so the absolute path for my destination, the remote directory on my Google Drive is *gd:Backup Docs*. Here's the example in the interactive prompt:
```
Enter a command. ('h' for help)
> n
Source (absolute path): /home/tgsachse/Backup Documents
Destination (absolute path): gd:Backup Docs
Interval (minutes): 180
Method (sync/copy/move): copy
Is this correct? (Y/n)
> y
```
Now that we have a new draft made, we have to write our changes to the drafts file that is used by the Viento daemon. After writing we can quit the setup utility. Run these commands:
```
Enter a command. ('h' for help)
> w
1 change saved to file.
Enter a command. ('h' for help)
> q
Are you sure you'd like to quit? (Y/n)
> y
```
That's it! If you'd like to enable the daemon to run at startup then enter this command:
```
$ viento enable
```
If the program prompts you to create a service file, enter 'y' to continue. This will create a service file at the listed location for [systemd](https://www.freedesktop.org/wiki/Software/systemd/) to read at startup each boot. Now run this last command to start the daemon!
```
$ viento start
```
You can check the status of the daemon with:
```
$ viento status
```
You can also check the log files located in the .viento folder, which is in your home directory by default.
```
$ cd ~/.viento/logs
$ ls
$ vim log1.log
```

That's it! Check out [Usage](Usage) for more detail about all the abilities of Viento.