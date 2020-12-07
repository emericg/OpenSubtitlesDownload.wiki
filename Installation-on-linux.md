## Installation on linux

* Download latest version from the [release page](https://github.com/emericg/OpenSubtitlesDownload/releases)

#### Per user install (recommended)

* Put _OpenSubtitlesDownload.py_ in your `/home/$USER/.local/bin` folder
* Make sure it's executable
* Put _desktop-files/OpenSubtitlesDownload-gnome.desktop_ in your `/home/$USER/.local/share/applications` folder

#### Global install

* Put _OpenSubtitlesDownload.py_ in your `/usr/bin` folder
* Make sure it's executable
* Put _desktop-files/OpenSubtitlesDownload-gnome.desktop_ in your `/usr/share/applications` folder

#### Customizations

You can either 
* edit the OpenSubtitlesDownload.py file directly to set different options (see this [wiki page](https://github.com/emericg/OpenSubtitlesDownload/wiki/Adjust-settings))
* edit the **exec=** line from the desktop file, and customize it like if you were using the CLI (see that [wiki page](https://github.com/emericg/OpenSubtitlesDownload/wiki/Usage-as-a-CLI-script))

## Using OpenSubtitlesDownload.py

OpenSubtitlesDownload will now appear if you right click on any video file, then **Open with another application** → **OpenSubtitlesDownload**
