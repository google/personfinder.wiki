| [« back to DeveloperGuide](DeveloperGuide) |
|:-----------------------------------------------|

You can develop on Linux, or Mac OS, or Windows-with-Cygwin.

<br>
<h2>Step 1. Get tools</h2>

You will probably be happiest if you do these steps in order.<br>
<br>
<font color='#777'>
<b>Python 2.7.x</b> (you may already have this; try running "python" or "python2.7" to check)<br>
<ul><li>All platforms: <a href='https://www.python.org/download/releases/2.7.6'>Download here</a> and install<br>
</li><li>Mac OS X: the pre-installed Python binaries are at /System/Library/Frameworks/Python.framework/Versions/2.x/bin/python2.x and are symlinked from /usr/bin/python2.x.  If you downloaded and installed a new version, it will be in /Library/Frameworks rather than /System/Library/Frameworks, and you'll need to <code>ln -s /Library/Frameworks/Python.framework/Versions/2.7/bin/python /usr/bin/python2.7</code></li></ul>

<b>Setuptools 0.6c11 and EasyInstall</b> (you may already have this; try running "easy_install" or "easy_install-2.7" to check)<br>
<ul><li>All platforms:  <a href='http://pypi.python.org/packages/source/s/setuptools/setuptools-0.6c11.tar.gz#md5=7df2a529a074f613b509fb44feefe74e'>Download</a>, then <code>tar xvfz</code> and <code>sudo python2.7 setup.py install</code> inside the extracted directory.<br>
</li><li>Ubuntu: <code>sudo apt-get install python-setuptools</code></li></ul>

<b>Git</b> — for revision control (you may already have this; try running "git" to check)<br>
<ul><li>All platforms: Download from <a href='http://git-scm.com/'>http://git-scm.com/</a> and install.</li></ul>

<b>PIL 1.1.7</b> — optional, only needed if you want to test photo uploading locally<br>
<ul><li>All platforms: <a href='http://effbot.org/downloads/Imaging-1.1.7.tar.gz'>Download</a> then <code>tar xvfz</code> and <code>sudo python2.7 setup.py install</code> inside the extracted directory.<br>
</font></li></ul>

<b>Latest App Engine SDK for Python</b>
<ul><li>All platforms:  Download the <b>Linux</b> zip file (regardless of your platform) of Google App Engine SDK for Python from  <a href='https://cloud.google.com/appengine/downloads'>here</a> and unzip in your home directory.</li></ul>

<b>py.test</b> — for running unit tests<br>
<ul><li>All platforms: <code>sudo easy_install-2.7 pytest</code></li></ul>

<b>Gettext</b> — for internationalization<br>
<ul><li>Linux: <code>sudo apt-get install gettext</code>
</li><li>Mac OS 10.7: <a href='http://www.ellert.se/PKGS/gettext-0.18.1.1/10.7/gettext.pkg.tar.gz'>Download</a>, double-click, and install.<br>
</li><li>Mac OS 10.8: <a href='http://www.ellert.se/PKGS/gettext-0.18.1.1-u/10.8/gettext.pkg.tar.gz'>Download</a>, double-click, and install.</li></ul>

**lxml** 3.5.0 or later - for running server tests
* ```sudo pip install lxml```
* Before 3.5.0 doesn't work.

**oauth2client** - To run some admin tools
* ```oauth2client```

<h2>Step 2. Get the code</h2>

<ul><li>Make a local clone of the code repository with this command.  (This assumes you want to put the code in a directory called <code>pf</code>:<br>
<blockquote><code>git clone https://github.com/google/personfinder.git pf</code></blockquote></li></ul>

<h2>Step 3. Run the app locally</h2>

All the following commands should be done from the application directory (the <code>pf</code> directory we created in the previous step).

<blockquote><code>cd pf</code></blockquote>

In one terminal, start a local server with this command:

<blockquote><code>tools/gae run app --port=8000</code> <font color='#ccc'># Brings up a local dev_appserver on port 8000</font></blockquote>

Now you should be able to use the app by going to <a href='http://localhost:8000/'>http://localhost:8000/</a> in a browser.

If this is the first time to run Person Finder on your machine, the page should show [Setup datastore] button at the top. Click it to initialize the database. It also creates a few example repositories such as "haiti" and "japan", which will appear in the list on the left of the homepage. See the next section to know what is "repository".

To make UI localization work, you need to run:

    $ tools/update_messages

<h2>Step 4. Run tests</h2>

To run both the unit and server tests, **shut down Person Finder app you ran in Step 3** (by pressing Ctrl+C) and run:

    tools/all_tests

It's expected that PhotoTests fails if you skipped installation of PIL above.

See [[HowToTest]] for more advanced way to run tests (e.g., run unit and server tests separately, run only a specific test).

<h2>Step 5. (optional) Set up additional repositories</h2>

Person Finder usually has one repository per crisis incident.  Each repository can be customized with a title, set of languages, announcements, and other settings.<br>
<br>
To create a new repository, go to the administration page at <code>http://localhost:8000/haiti/admin</code> and next to "Select a repository" choose "Create new...", then fill in the box with a new repository identifier and click Create.  You can then edit the settings page for your newly created repository and click "Save these settings" to save your edits.<br>
<br>
If you would like to be able to read and write data in your new repository through the Person Finder API, you will need to create an API key, which you can do at <code>http://localhost:8000/</code><font color='#800'><var>repo</var></font><code>/admin/api_keys</code> (replace <font color='#800'><var>repo</var></font> with your repository identifier).

<h2>Step 6. (optional) Run the app on AppEngine</h2>

Sometimes you may want to run your own Person Finder on AppEngine, not locally, because you want to share the server with others, you want to test something which doesn't work locally, etc.

First, create a new AppEngine app in [appengine.google.com](http://appengine.google.com). 

Next, upload your code to AppEngine by this command. Replace my-app-id with the AppEngine app ID of your app just created:

    tools/gae update app -A my-app-id --oauth2 --noauth_local_webserver

Now, your Person Finder is available at: http://my-app-id.appspot.com/

If this is the first time to run Person Finder on the AppEngine app, click [Setup datastore] button on the top of the page.

Some tips:

* Person Finder would exceed free quota of AppEngine due to its cron jobs. You can avoid it by temporarily delete app/cron.yaml before uploading.
* You may need to generate and input your [application specific password](https://security.google.com/settings/security/apppasswords) for tools/console if you have enabled 2-Step-Verification in your Google account.
* To allow other people to access the admin page of your Person Finder ( http://my-app-id.appspot.com/global/admin ), add them to the admin of your AppEngine app.

<table><thead><th> <a href='DeveloperGuide'>« back to DeveloperGuide</a> </th></thead><tbody>
