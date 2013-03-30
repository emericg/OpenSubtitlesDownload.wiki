Welcome to the **opensubtitles-download** wiki!

This little software written in _python_ is build to help you **finding and downloading video subtitles**. It can be used as a _nautilus script_, or as a _simple software_ working under GNOME or KDE desktop environments.

The subtitles are downloaded from [www.opensubtitles.org](www.opensubtitles.org). Please note that this software is not affiliated with www.opensubtitles.org website.
The subtitles search is done by **extracting a hash from the video file** and not by using the filename, this way you have more chance to get the correct subtitles for your video, **avoiding synchronization problems**.


# Installation

### Download
You can download the script on [this page](https://github.com/emericg/opensubtitles-download/downloads).

### Requirements
* python2 or python3
* wget
* gzip
* zenity (for native GNOME desktop environment / can also be used in a KDE desktop environment)
* kdialog (for native KDE desktop environment / note: deprecated)

### Installation
* [[Installation as a nautilus script]]
* [[Installation under GNOME desktop environment]]

### Adjust settings

You can **adjust several settings** to make opensubtitles-download **even better**! See more on the [[Adjust settings]] page.

Available **options** includes:

* Language selection
* GUI window size
* Additionnal columns for the subtitles selection window
* Language codes embeded into the subtitles files names

# Get involved

### Users
You can help us finding bugs, proposing new functionalities and more directly on this website! Click on the "New issue" button in the menu to do that.

### Developers
You can browse the git repository here on GitHub and submit patches!
If you want write permission for this repository, just ask me at [emeric.grange@gmail.com](mailto:emeric.grange@gmail.com).

# License
*OpenSubtitles download* is released under the [GPL v3](http://www.gnu.org/licenses/gpl.html) license


# Screenshots

![Start subtitles search](http://emericgrange.com/archives/opensubtitles-download/osd_start.png)

![Download selected subtitles](http://emericgrange.com/archives/opensubtitles-download/osd_download.png)

If multiple subtitles are available, just pick one from the list!
![Multiple subtitles selection](http://www.emericdev.com/wp-content/uploads/2010/05/osd_select.png)

Enjoy your subtitled video!
![Enjoy your subtitled video!](http://emericgrange.com/archives/opensubtitles-download/osd_watch.png)