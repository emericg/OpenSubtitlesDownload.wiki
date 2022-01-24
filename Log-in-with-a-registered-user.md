## January 2022 update: OpenSubtitles.org hacked

In January 2022 the OpenSubtitles.org website has been **targeted by hackers**, who managed to steal all user's data. Therefore **it is necessary for all users to reset their password** in order to continue using the website and its API.
If you are concerned by this issue, the symptoms are **401 unauthorized** error messages (same as when you are not logged in).

To continue using OpenSubtitlesDownload you simply need to:

- [Reset your password](https://forum.opensubtitles.org/app.php/user/forgot_password) on opensubtitles.org website
- You can read more about the hack on OpenSubtitles [forum thread](https://forum.opensubtitles.org/viewtopic.php?f=1&t=17685&p=46818#p46818)



## OpenSubtitles API is available only for logged users

Here is a communication from [opensubtitles.org](https://opensubtitles.org)

```
API REQUESTS MUST BE AUTHENTICATED

With Covid-19 pandemic requests for our API went skyrocket, our servers could not handle so much traffic, so we decided to limit API usage just to authenticated requests for User Agents. In short it means, you have to provide opensubtitles.org username and password in LogIn() method.

We are avare some of user agents doesn't implement authentication for numerous reasons.

What you can do for fix, if your app is affected:
- let your users know about this change
- implement LogIn() into your app with user authentication
- contact us for pricing, so your app can send unathenticated requests (e.g. if you have free and pro version of your app, it is possible free will work only with authenticated requests and pro works as before)

More info on our forum: https://forum.opensubtitles.org/viewtopic.php?f=11&t=17110

We are actively blocking IPs, which are sending unathenticated requests
```

Following a recent policy change from opensubtitles.org, the API is now available only for logged users.  
If you are concerned by this issue, the symptoms are **401 unauthorized** error messages. If you try too many times without a valid account, know that your IP address will be banned for 24 H.

To continue using OpenSubtitlesDownload you simply need to:

- [Create an account](https://www.opensubtitles.org/en/newuser) on opensubtitles.org website
- Use that account with the script:

### Using an account by editing the script

Edit your _OpenSubtitlesDownload.py_ file and look for the "_Opensubtitles.org server settings_" section at the beginning of the file.  
Look for **osd_username** and **osd_password** fields.

<pre>
osd_username = 'set your username'
osd_password = 'chosen password'
</pre>

### Using an account with the CLI

You can also set the username and password directly when using the CLI, by using _--username_ and _--password_ arguments.