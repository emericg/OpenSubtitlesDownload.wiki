### Installation

* Download latest version from the [release page](https://github.com/emericg/OpenSubtitlesDownload/releases) and extract it anywhere you want

* Make it executable

> $ wget https://raw.githubusercontent.com/emericg/OpenSubtitlesDownload/master/OpenSubtitlesDownload.py  
> $ chmod u+x OpenSubtitlesDownload.py  

### Usage

* Pass one or more video file(s) without any prefix
* Use custom arguments to change settings
* The order of the arguments is not important

#### Force CLI mode

By default, the script auto-detect which GUI you are using (GNOME or KDE based desktop environment) and fallback to CLI mode only if no compatible desktop environment is running (like unknown DE or macOS/Windows). You may want to manually edit the script and set the **gui** variable to **cli**.  

> opt_gui = 'cli'

Exemple:
> ./OpenSubtitlesDownload.py --cli --auto '/media/video1.mkv' '/media/video2.mp4'

#### Arguments available (use either short or long prefix):
* **--help** (or -h) [_Show help and exit_]
* **--verbose** (or -v) [_Force verbose output_]
* **--cli** [_Force CLI mode_]
* **--gui GUI** (or -g GUI) [_Select the GUI type, from these options: auto, kde, gnome, cli (default: --gui auto)_]
* **--lang LANG** (or -l LANG) [_Specify the language in which the subtitles should be downloaded (default: --lang eng). Syntax: "-l eng,fre" to search in both language. "-l eng -l fre" to download both language)_]
* **--skip** (or -i) [_Skip search if an existing subtitles file is detected_]
* **--search MODE** (or -s MODE) [_Search mode: hash, filename, hash_then_filename, hash_and_filename (default: hash_then_filename)_]
* **--select MODE** (or -t MODE) [_Selection mode: manual, default, auto_]
* **--auto** [_Trigger automatic selection and download of the best subtitles found_]
* **--output PATH** (or -o PATH) [_Override subtitles download path_]