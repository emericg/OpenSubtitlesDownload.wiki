### Installation as a nautilus script, using nautilus

* Download the correct package

* Extract "opensubtitles-download.py" into the nautilus-scripts folder
 * Gnome 3: you can find this folder at '~/.local/share/nautilus/scripts'
 * Gnome 2: you can find this folder at '~/.gnome2/nautilus-scripts'
 * or in nautilus by doing a right click inside a folder, **Scripts** → **Open scripts folder** (Note: The submenu 'Scripts' only appears once you have at least one script in the scripts directory)

* Make it executable (right click on the script file, **Properties** → **Permissions** → **Allow executing file as program**)

### Installation as a nautilus script, using the terminal

* Download the correct package
* Extract "opensubtitles-download.py"
Installation with GNOME 3
<pre>
cp /where/is/your/opensubtitles-download.py ~/.local/share/nautilus/scripts/opensubtitles-download.py
chmod u+x ~/.local/share/nautilus/scripts/opensubtitles-download.py
</pre>

Installation with GNOME 2
<pre>
cp /where/is/your/opensubtitles-download.py ~/.gnome2/nautilus-scripts/opensubtitles-download.py
chmod u+x ~/.gnome2/nautilus-scripts/opensubtitles-download.py
</pre>

### Utilization
In a nautilus windows, right click on a video file, **Scripts** → **opensubtitles-download.py**

It will show you a list of subtitles found on www.opensubtitles.org. Select the one you want, and it will be downloaded and saved with the same name as the video and with the correct subtitle extension.

Your player will now detect automatically the subtitle when playing your video.