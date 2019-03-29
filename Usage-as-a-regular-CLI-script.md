### Installation

* Download the correct package
* Extract "OpenSubtitlesDownload.py" anywhere you want
* Make it executable

> $ wget https://github.com/emericg/OpenSubtitlesDownload/archive/master.zip  
> $ unzip master.zip  
> $ cp OpenSubtitlesDownload/OpenSubtitlesDownload.py ~/anywhereyouwant/OpenSubtitlesDownload.py  
> $ chmod u+x ~/anywhereyouwant/OpenSubtitlesDownload.py  

### Usage

#### Force CLI mode

By default, the script auto-detect which GUI you are using (GNOME or KDE based desktop environment) and fallback to CLI mode only if no compatible desktop environment is running (like unknown DE or macOS/Windows). You may want to manually edit the script and set the **gui** variable to **cli**.  

> opt_gui = 'cli'

#### Arguments

* Pass one or more video file(s) without any prefix
* The order of the arguments is not important
* Use either short or long prefix

Arguments available:
* **--help** (or -h) [_Show help and exit_]
* **--verbose** (or -v) [_Force verbose output_]
* **--cli** [_Force CLI mode_]
* **--auto** [_Force automatic selection and download of the best subtitles found_]
* **--gui GUI** (or -g GUI) [_Select the GUI type, from these options: auto, kde, gnome, cli (default: --gui auto)_]
* **--lang LANG** (or -l LANG) [_Specify the language in which the subtitles should be downloaded (default: --lang eng). Syntax: "-l eng,fre" to search in both language. "-l eng -l fre" to download both language)_]
* **--search MODE** (or -s MODE) [_Search mode: hash, filename, hash_then_filename, hash_and_filename (default: hash_then_filename)_]
* **--select MODE** (or -t MODE) [_Selection mode: manual, default, auto_]

Exemple:
> ./OpenSubtitlesDownload.py --cli --auto '/media/video1.mkv' '/media/video2.mp4'