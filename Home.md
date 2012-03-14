Welcome to the **opensubtitles-download** wiki!

This little software written in _python_ is build to help you **finding and downloading video subtitles**. It can be used as a _nautilus script_, or as a _simple software_ working under Gnome or KDE desktop environments.

The subtitles are downloaded from [www.opensubtitles.org](www.opensubtitles.org). Please note that this software is not affiliated with www.opensubtitles.org website.
The subtitles search is done by **extracting a hash from the video file** and not by using the filename, this way you have more chance to get the correct subtitles for your video, **avoiding synchronization problems**.


# Installation

### Download
You can download the script on [this page](https://github.com/emericg/opensubtitles-download/downloads).

### Requirements
* python2 (see [[modifications for python3]])
* wget
* gzip
* zenity (for Gnome desktop environment)
* kdialog (for KDE desktop environment)

### Installation
* [[Installation as a nautilus script]]
* [[Installation under Gnome desktop environment]]
* [[Installation under KDE desktop environment]]

### Change search language
Edit your **opensubtitles-download.py** file. Look for the SubLanguageIDs parameter and change it with the search language you want. You will need to uses a 2-letter ([ISO 639](http://en.wikipedia.org/wiki/ISO_639)-1) or 3-letter ([ISO 639](http://en.wikipedia.org/wiki/ISO_639)-2) language codes. You can check this [[SubLanguageID]]s list, or use [the one from opensubtitles.org](http://www.opensubtitles.org/addons/export_languages.php). The default language is English.
<pre>
SubLanguageIDs = ['eng']
</pre>

You can also search for subtitles in several languages ​​**at once**. To do that, you need to change your SubLanguageIDs like this (:

**Option 1** download the first language available only

* If there is only one subtitle found (either English or French), it will be automatically downloaded.
* If there is several subtitles found (either English and/or French), the user will see the "selection window" with all subtitles found in it, and can choose which subtitle he want with the help of a "language" column.

<pre>
SubLanguageIDs = ['eng,fre']
</pre>

**Option 2** download all selected languages

* If there is only one subtitle found (either English of French), it will be automatically downloaded.
* If there is only one English AND one French subtitle found, they will be automatically downloaded.
* If there is several subtitles found (English and/or French), the user will see a different "selection window" for each language.

<pre>
SubLanguageIDs = ['eng','fre']
</pre>

# Get involved

### Users
You can help us finding bugs, proposing new functionalities and more directly on this website! Click on the "New issue" button in the menu to do that.

### Developers
You can browse the git repository here on GitHub and submit patches!
If you want write permission for this repository, just ask me at emeric.grange@gmail.com.


# License
*OpenSubtitles download* is released under the [GPL v3](http://www.gnu.org/licenses/gpl.html) license


# Screenshots

![Start subtitles search](http://emericgrange.com/archives/opensubtitles-download/osd_start.png)

![Download selected subtitles](http://emericgrange.com/archives/opensubtitles-download/osd_download.png)

If multiple subtitles are available, just pick one from the list!
![Multiple subtitles selection](http://www.emericdev.com/wp-content/uploads/2010/05/osd_select.png)

Enjoy your subtitled video!
![Enjoy your subtitled video!](http://emericgrange.com/archives/opensubtitles-download/osd_watch.png)