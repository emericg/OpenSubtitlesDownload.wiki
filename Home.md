Welcome to the **opensubtitles-download** wiki !

This little software written in _python_ is build to help you **finding and downloading video subtitles**. It can be used as a _nautilus script_, or as a _simple software_ working under Gnome or KDE desktop environments.

The subtitles are downloaded from [www.opensubtitles.org](www.opensubtitles.org). Please note that this software is not affiliated with www.opensubtitles.org website.
The subtitle search is done **extracting a hash from the video file** beside using the filename, this way you have more chance to get the correct subtitle for your video, **avoiding synchronization problems**.


# Installation

### Requirements
* python2 (see [[modifications for python3]])
* wget
* gzip
* zenity (for Gnome environments)
* kdialog (for KDE environments)

### Installation
* [[Installation as a nautilus script]]
* [[Installation under gnome environment]]

### Language selection
Edit your **opensubtitles-download.py** file

Look for the [[SubLanguageID]] parameter and change it with the one corresponding with the language you want. To do that, check this [[SubLanguageID]] list.

<pre>
SubLanguageID = 'eng'
</pre>


# Get involved

### Users
You can help us finding bugs, proposing new functionalities and more directly on this website ! Click on the "New issue" button in the menu to do that.

### Programmers
You can browse the git repository here on GitHub and submit patches !
If you want write permission for this repository, just ask me at emeric.grange@gmail.com.


# License
*OpenSubtitles download* is released under the [GPL v3](http://www.gnu.org/licenses/gpl.html) license


# Screenshots

![Start subtitle search](http://emericgrange.com/archives/opensubtitles-download/osd_start.png)

![Download selected subtitle](http://emericgrange.com/archives/opensubtitles-download/osd_download.png)

If multiple subtitles are available, just pick one from the list !
![Multiple subtitles selection](http://www.emericdev.com/wp-content/uploads/2010/05/osd_select.png)

Enjoy your subtitled video !
![Enjoy your subtitled video !](http://emericgrange.com/archives/opensubtitles-download/osd_watch.png)