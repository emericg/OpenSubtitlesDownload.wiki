Welcome to the **opensubtitles-download** wiki!

This little software, written in _python_, is built to help you quickly **find and download subtitles for your favorite videos**. It can be used as a _nautilus script_, or as a _regular application_ working under GNOME or KDE desktop environments. You can also use it in full _console mode_!

The subtitles are downloaded from [OpenSubtitles.org](www.opensubtitles.org). The search is done by precisely identifying your videos using a hash computed from your files, and not by using filenames. This way, you have more chance to get the **exact subtitles corresponding to your videos**, avoiding synchronization problems between the subtitles and the soundtrack.

Subtitles service is powered by [www.opensubtitles.org](www.opensubtitles.org). Big thanks to their hard work on this amazing project! Be sure to [give them your support](http://www.opensubtitles.org/support) if you appreciate the service provided, they sure need donations for handling ever growing hosting costs!

# Features

- Query subtitles in more than 60 different languages for documentaries, movies, TV shows and more...
- Query subtitles in multiple languages at once.
- Select multiple video files to search their subtitles simultaneously.
- Use a GNOME/GTK or KDE/Qt GUI depending on your desktop environment, or just use the CLI!
- Select different target languages to search them simultaneously.
- Detect valid video files (using mime types and file extensions).
- Detect correct video titles by computing hash file signatures, not by reading the filenames.
- Download subtitles automatically if only one is available, select the one you want otherwise.
- Rename downloaded subtitles to match source video file. Possibility to append the language code to the file name (ex: movie_en.srt).

# Installation

### Download
You can download this script on [the download page](wiki/Download-the-software).

### Requirements
* python (version 2 or 3)
* wget & gzip
* zenity (for native GNOME desktop environment integration)
* kdialog (for native KDE desktop environment integration)
- basic unix tools: wget & gzip (subtitles download), ps & grep (gui autodetection)

### Installation
* [[Installation as a nautilus script]]
* [[Installation under GNOME desktop environment]]

### Adjust various settings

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
*OpenSubtitles download* is a free software released under the [GPL v3](http://www.gnu.org/licenses/gpl.html) license.

# Screenshots

![Start subtitles search](http://emericgrange.com/archives/opensubtitles-download/osd_start.png)

![Download selected subtitles](http://emericgrange.com/archives/opensubtitles-download/osd_download.png)

If multiple subtitles are available, just pick one from the list!
![Multiple subtitles selection](http://www.emericdev.com/wp-content/uploads/2010/05/osd_select.png)

Enjoy your subtitled video!
![Enjoy your subtitled video!](http://emericgrange.com/archives/opensubtitles-download/osd_watch.png)