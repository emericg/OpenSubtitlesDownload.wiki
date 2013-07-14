### Installation as a nautilus script, using nautilus

* Download the correct package

* Extract "opensubtitles-download.py" into the nautilus-scripts folder
 * [Gnome 3] you can find (or create) this folder at '~/.local/share/nautilus/scripts'
 * [Gnome 2] you can find (or create) this folder at '~/.gnome2/nautilus-scripts'
 * or find it with nautilus, by "right clicking" a folder or a file, **Scripts** → **Open scripts folder** (Note: The submenu 'Scripts' only appears once you have at least one script in the scripts directory)

* Make it executable (right click on the script file, **Properties** → **Permissions** → **Allow executing file as program**)


### Installation as a nautilus script, using a terminal

* Download the correct package
* Extract "opensubtitles-download.py"

Installation under **Gnome 3** desktop environment
<pre>
mkdir -p ~/.local/share/nautilus/scripts
cp opensubtitles-download.py ~/.local/share/nautilus/scripts/opensubtitles-download.py
chmod u+x ~/.local/share/nautilus/scripts/opensubtitles-download.py
</pre>

Installation under **Gnome 2** desktop environment
<pre>
mkdir -p ~/.gnome2/nautilus-scripts
cp opensubtitles-download.py ~/.gnome2/nautilus-scripts/opensubtitles-download.py
chmod u+x ~/.gnome2/nautilus-scripts/opensubtitles-download.py
</pre>


### Utilization

In a nautilus windows, right click on a video file, **Scripts** → **opensubtitles-download.py**

It will show you a list of subtitles found on www.opensubtitles.org. Select the one you want, and it will be downloaded and saved with the same name as the video and with the correct subtitle extension.

Your player will now detect automatically the subtitle when playing your video.