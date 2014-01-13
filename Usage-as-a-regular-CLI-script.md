
## Installation as a CLI script

* Download the correct package
* Extract "OpenSubtitlesDownload.py" anywhere you want
* Make it executable

> $ wget https://github.com/emericg/OpenSubtitlesDownload/archive/master.zip  
> $ unzip master.zip  
> $ cp OpenSubtitlesDownload/OpenSubtitlesDownload.py ~/anywhereyouwant/OpenSubtitlesDownload.py  
> $ chmod u+x ~/.local/share/nautilus/scripts/OpenSubtitlesDownload.py  

## Usage

### Force CLI mode

By default, the script auto-detect which GUI you are using (GNOME or KDE based desktop environment) and fallback to CLI mode only if no desktop environment is running. You may want to manually edit the script and set the **gui** variable to **cli**.  

> gui = 'cli'

### Arguments

* Pass one or more video file(s) without any prefix
* --gui OR -g (Select the gui type, from these options: auto, kde, gnome, cli (default: auto))
* --auto OR -a (Automatically choose the best subtitles, without human interaction)
* --lang OR -l (Specify the language in which the subtitles should be downloaded. Syntax: "-l eng,fre" to search in both language. "-l eng -l fre" to download both language)
