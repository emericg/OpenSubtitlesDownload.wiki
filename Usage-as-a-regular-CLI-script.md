### Installation

* Download the correct package
* Extract "OpenSubtitlesDownload.py" anywhere you want
* Make it executable

> $ wget https://github.com/emericg/OpenSubtitlesDownload/archive/master.zip  
> $ unzip master.zip  
> $ cp OpenSubtitlesDownload/OpenSubtitlesDownload.py ~/anywhereyouwant/OpenSubtitlesDownload.py  
> $ chmod u+x ~/.local/share/nautilus/scripts/OpenSubtitlesDownload.py  

### Usage

#### Force CLI mode

By default, the script auto-detect which GUI you are using (GNOME or KDE based desktop environment) and fallback to CLI mode only if no desktop environment is running. You may want to manually edit the script and set the **gui** variable to **cli**.  

> opt_gui = 'cli'

#### Arguments

* Pass one or more video file(s) without any prefix
* The order of the arguments is not important
* Use either short or long prefix

Arguments available:
* **--help** (or -h) [_Show help and exit_]
* **--verbose** (or -v) [_Enables verbose output (default: disabled)_]
* **--auto** (or -a) [_Automatically choose the best subtitles, without human interaction (default: disabled)_]
* **--gui GUI** (or -g GUI) [_Select the GUI type, from these options: auto, kde, gnome, cli (default: --gui auto)_]
* **--lang LANG** (or -l LANG) [_Specify the language in which the subtitles should be downloaded (default: --lang eng). Syntax: "-l eng,fre" to search in both language. "-l eng -l fre" to download both language_)]

Exemple:
> ./OpenSubtitlesDownload.py -g cli -a '/media/video1.mkv' '/media/video2.mp4'