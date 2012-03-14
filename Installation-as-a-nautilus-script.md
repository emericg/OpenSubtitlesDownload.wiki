### Installation as a nautilus script

* Download the correct package

* Extract "opensubtitles-download.py" into the nautilus-scripts folder (you can find this folder in '~/.gnome2/nautilus-scripts')

* Make it executable

<pre>
cp /where/is/your/opensubtitles-download.py ~/.gnome2/nautilus-scripts/opensubtitles-download.py
chmod u+x ~/.gnome2/nautilus-scripts/opensubtitles-download.py
</pre>

If you are using Gnome 3...
<pre>
cp /where/is/your/opensubtitles-download.py ~/.gnome3/nautilus-scripts/opensubtitles-download.py
chmod u+x ~/.gnome3/nautilus-scripts/opensubtitles-download.py
</pre>

### Utilization
In a nautilus windows, *right click on a video file* -> scripts -> opensubtitles-download.py

It will show you a list of subtitles found on www.opensubtitles.org. Select the one you want, and it will be downloaded and saved with the same name as the video and with the correct subtitle extension.

Your player will now detect automatically the subtitle when playing your video.