**0.6.0 Beta**  
* New Linux Man page, accessible from the command line
* Detailed wiki on GitHub
* Extensive help from within the setup utility (potentially just display the man page)
* Check user's Rclone setup and prompt user if Rclone has not yet been set up
* Fix reaction bug (does not appear to be working in 0.5.0 beta)

**0.7.0 Beta**
* Goal is to get past this release before August 18th, afterwards school starts and development will likely slow
* Installation via PIP
* Support for Fedora and Ubuntu package management
* Inclusion of a setup.py script for portability
* Initial promotion

**0.8.0 Beta**
* Danger signals to warn the user when the program is transferring to prevent shutdowns during transfers

**0.9.0 Beta**
* Support for options for individual drafts (such as disabling stats, reactions, learning)
* Support for rclone flags for individual drafts (i.e. full support for rclone command functionality

**1.0.0 Release**
* New optional 'learning' using custom machine learning algorithms
* Learning will be either using home-made algorithms or TensorFlow
* This learning will allow the program to increase transfer intervals during peak hours and reduce intervals during off hours

**1.1.0 Release**
* Setup script face-lift
* Modularization of certain CLI methods into separate project so other people can take advantage of them