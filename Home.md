Welcome to the **OpenSubtitlesDownload.py** wiki!

OpenSubtitlesDownload.py is a small Linux software written in _python_, built to help you **quickly find and download subtitles for your favorite videos**. It can be used as a _nautilus script_, or as a _regular application_ working under GNOME or KDE desktop environments. You can also use it in full CLI (_Command Line Interface_) mode!

The subtitles search is done by precisely identifying your videos using a hash computed from your files, and not by using filenames. This way, you have more chance to get the **exact subtitles corresponding to your videos**, avoiding synchronization problems between the subtitles and the soundtrack.

The subtitles search and download service is powered by [OpenSubtitles.org](http://www.opensubtitles.org). Big thanks to their hard work on this amazing project! Be sure to [give them your support](http://www.opensubtitles.org/support) if you appreciate the service provided, they sure need donations for handling ever growing hosting costs!

# Features

- Use a GNOME/GTK or KDE/Qt GUI depending on your desktop environment, or just use the CLI!
- Query subtitles in more than 60 different languages for documentaries, movies, TV shows and more...
- Query subtitles in multiple languages at once.
- Query subtitles for multiple video files at once.
- Detect valid video files (using mime types and file extensions).
- Detect correct video titles by computing hash file signatures in order to download synced subtitles!
- If the movie detection fails, filename will still be used.
- Download subtitles automatically if only one is available, choose the one you want otherwise.
- Rename downloaded subtitles to match source video file. Possibility to append the language code to the file name (ex: movie_en.srt).

# Installation

### Download
You can find every version of this script on [the release page](https://github.com/emericg/OpenSubtitlesDownload/releases).

### Requirements
* python (version 2 or 3)
* wget & gzip
* zenity (for native GNOME desktop environment integration)
* kdialog (for native KDE desktop environment integration)
- basic unix tools: wget & gzip (subtitles download), ps & grep (GUI autodetection)

### Installation
* [[Usage as a regular CLI script]]
* [[Installation as a nautilus script]] (preferred method)
* [[Installation under GNOME desktop environment]]
* [[Installation under KDE desktop environment]]

### Adjust various settings

You can **adjust several settings** to make OpenSubtitlesDownload.py even **better experience** suiting your every needs! Learn more on the [[Adjust settings]] page.

Available **settings** includes:

* Language selection
* Full automatic mode
* GUI window size
* Additionnal columns for the subtitles selection window
* Language codes embeded into the subtitles files names

# Get involved

### Users
You can help us finding bugs, proposing new functionalities and more directly on this website! Click on the "New issue" button in the menu to do that.

### Developers
You can browse the git repository here on GitHub, and submit patches and push requests!

# License

*OpenSubtitlesDownload.py* is a free software released under the [GPL v3](http://www.gnu.org/licenses/gpl.html) license.

# Screenshots

![Start subtitles search](http://gnome-look.org/CONTENT/content-pre1/127116-1.png)

![Download selected subtitles](http://gnome-look.org/CONTENT/content-pre2/127116-2.png)

If multiple subtitles are available, just pick one from the list!
![Multiple subtitles selection](http://gnome-look.org/CONTENT/content-pre3/127116-3.png)

Enjoy your subtitled video!
![Enjoy your subtitled video!](https://raw.githubusercontent.com/emericg/OpenSubtitlesDownload/screenshots/enjoy-sintel.jpg)