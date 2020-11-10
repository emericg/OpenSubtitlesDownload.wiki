Welcome to the **OpenSubtitlesDownload.py** wiki!

**OpenSubtitlesDownload.py** is a small software written in Python, built to help you **quickly find and download subtitles** for your favorite videos. It can be used as a nautilus script, or as a regular application working under GNOME or KDE desktop environments. You can also use it in full CLI mode (Command Line Interface) on your NAS, Raspberry Pi or anywhere you want really, as long as you have a working Python interpreter.

The subtitles search is done by precisly **identifying your video files** by computing unique movie hash sums. This way, you have more chance to find the **exact subtitles for your videos**, avoiding synchronization problems between the subtitles and the soundtrack. But what if that doesn't work? Well, a search with the filename will be performed, but be aware: results are a bit more... unpredictable (don't worry, you will be warned! and you can even disable this feature if you want).

The subtitles search and download service is powered by [opensubtitles.org](https://www.opensubtitles.org). Big thanks to their hard work on this amazing project! Be sure to [give them your support](https://www.opensubtitles.org/en/support) if you appreciate the service provided, they sure need donations for handling the ever growing hosting costs!

# Installation

### Download
You can find every version and changelogs for OpenSubtitlesDownload on [the releases page](https://github.com/emericg/OpenSubtitlesDownload/releases).

### Requirements
* python (version 2 or 3)
* zenity (only needed for native GNOME desktop environment integration)
* kdialog (only needed for native KDE desktop environment integration)
* basic unix tools (only needed for GUIs): wget & gzip (GUI subtitles download), ps & grep (GUI auto-detection)

### Installation
* [[Usage as a CLI script]]
* [[Usage as a nautilus script]] (preferred method)
* [[Installation on linux, with GNOME desktop]]
* [[Installation on linux, with KDE desktop]]
* [[Installation on macOS]]
* [[Installation on Windows]]

### Use a valid user account

[[Log in with a registered user]] like explained on this page if you experience **401 unauthorized** errors.

### Adjust various settings

You can **adjust several settings** to make OpenSubtitlesDownload.py even **better experience** suiting your every needs! Learn more on the [[Adjust settings]] page.

Available **settings** includes:

* Language(s) selection
* Full automatic mode
* GUI window size
* Additional columns for the subtitles selection window
* Language codes embedded into the subtitles files names
* And more!

# Screenshots!

![Start subtitles search](https://raw.githubusercontent.com/emericg/OpenSubtitlesDownload/screenshots/osd_screenshot_launch.png)

![Download selected subtitles](https://raw.githubusercontent.com/emericg/OpenSubtitlesDownload/screenshots/osd_screenshot_autodownload.png)

Enjoy your subtitled video!
![Enjoy your subtitled video!](https://raw.githubusercontent.com/emericg/OpenSubtitlesDownload/screenshots/enjoy-sintel.jpg)

If multiple subtitles are available, just pick one from the list!
![Multiple subtitles selection](https://raw.githubusercontent.com/emericg/OpenSubtitlesDownload/screenshots/osd_screenshot_selection.png)

You can even enables more infos on the selection windows:
![Custom subtitles selection](https://raw.githubusercontent.com/emericg/OpenSubtitlesDownload/screenshots/osd_screenshot_selection_custom.png)

Use OpenSubtitlesDownload to search for subtitles in different languages simultaneously:
![Multiple languages](https://raw.githubusercontent.com/emericg/OpenSubtitlesDownload/screenshots/osd_screenshot_selection_language.png)

# Get involved

### Users
You can help us find and report bugs, propose new features, help with the documentation and more! Visit the [Issues](https://github.com/emericg/OpenSubtitlesDownload/issues) section to start!

### Developers
You can browse the code on the GitHub page, submit patches and pull requests! Your help would be greatly appreciated ;-)

# License

OpenSubtitlesDownload.py is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version.  
Read the [full license](https://www.gnu.org/licenses/gpl-3.0.txt) on the FSF website.

Emeric Grange <emeric.grange@gmail.com>