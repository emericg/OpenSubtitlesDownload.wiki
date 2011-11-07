OpenSubtitles Download works well with **python 3.x** !

### Python interpreter

The default hashbang for OpenSubtitles Download is :
<pre>
#!/usr/bin/python
</pre>

Depending on your system installation, you may have both version 2.x and 3.x of the python interpreter installed simultaneously.
If you want to use OpenSubtitles Download with a specific interpreter, set the very first line of the script to :
<pre>
#!/usr/bin/python2
</pre>
or
<pre>
#!/usr/bin/python3
</pre>

### Change xml rpc library import

You just have to manually modify line 32 of the script, from :
<pre>
"from xmlrpclib import ServerProxy, Error"
</pre>
to :
<pre>
"from xmlrpc.client import ServerProxy, Error"
</pre>