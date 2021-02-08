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

<b>PIP</b> (you may already have this; try running "pip" to check)<br>
<ul><li>All platforms: <code>curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py && sudo python get-pip.py</code></li></ul>

<b>Git</b> — for revision control (you may already have this; try running "git" to check)<br>
<ul><li>All platforms: Download from <a href='http://git-scm.com/'>http://git-scm.com/</a> and install.</li></ul>

<b>Latest Google Cloud SDK (App Engine SDK is included)</b>
<ul>
  <li>All platforms:  Follow "Installation instructions" section in the <a href="https://cloud.google.com/sdk/docs/install">instructions</a>. Use the provided script to add it to your path. Person Finder has not fully migrated from `appcfg` command to `gcloud` command</li>
  <li>Set environment variable APPENGINE_DIR to point to google_appengine directory of the SDK (e.g. <code>$HOME/opt/google-cloud-sdk/platform/google_appengine</code>.</li>
</ul>

<b>Some python libraries available via PIP</b>
* Optional but if you want to use `virtualenv`, make sure to install and activate if before you run the following `pip` (see below)
* ```pip install pytest 'lxml>=3.5.0' cssselect oauth2client modernize mock pylint yapf parameterized flake8```

<b>virtualenv</b> — optional, only needed if you want separate Python environment for this project from others.
```
pip install virtualenv
python -m virtualenv venv 
source venv/bin/activate. # Activate the virtual environment
```
Typical shell prompt indicates that you are in `venv` - e.g. `(venv) ...`. If not, make sure your version is pointing to `venv` directory created above by `pip --version` etc.

<b>Gettext</b> — for internationalization<br>
<ul><li>Linux: <code>sudo apt-get install gettext</code>
</li><li>Mac OS 10.7: <a href='http://www.ellert.se/PKGS/gettext-0.18.1.1/10.7/gettext.pkg.tar.gz'>Download</a>, double-click, and install.<br>
</li><li>Mac OS 10.8: <a href='http://www.ellert.se/PKGS/gettext-0.18.1.1-u/10.8/gettext.pkg.tar.gz'>Download</a>, double-click, and install.</li></ul>

<b>PIL 1.1.7</b> — optional, only needed if you want to test photo uploading locally<br>
<ul><li>All platforms: <a href='http://effbot.org/downloads/Imaging-1.1.7.tar.gz'>Download</a> then <code>tar xvf</code> and <code>sudo python2.7 setup.py install</code> inside the extracted directory.<br>
</font></li></ul>

<h2>Step 2. Get the code</h2>

<ul>
<li>Make a local clone of the code repository with this command.  (This assumes you want to put the code in a directory called <code>pf</code>:<br>
<blockquote><code>git clone https://github.com/google/personfinder.git pf</code></blockquote></li>
<li>Install the app's dependencies into the app/vendors directory:<br>
<code>pip install -r requirements.txt -t app/vendors</code><br>
(Note that these are different than the dependencies installed above: for example, the dependencies above include libraries used for development but not used by the app's code itself.)
</ul>

<h2>Step 3. Run the app locally</h2>

All the following commands should be done from the application directory (the <code>pf</code> directory we created in the previous step).

<blockquote><code>cd pf</code></blockquote>

In one terminal, start a local server with this command:

<blockquote><code>dev_appserver.py app</code> <font color='#ccc'># Brings up a local dev_appserver on port 8080</font></blockquote>

Now you should be able to use the app by going to <a href='http://localhost:8000/'>http://localhost:8080/</a> in a browser.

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

To publish your Person Finder so that it's accessible by others, follow steps below to run it on Google App Engine.

1.  Create a new GCP project and AppEngine application using [the GCP Console](https://console.cloud.google.com/projectselector/appengine/create?lang=python&st=true). 

    > Note that the **project ID** (not the **project name**) of your GCP project is used as the domain name of your Person Finder (e.g., https://my-project-id.appspot.com). Make sure to specify whatever you want. You can also use a domain name you own ([document](https://cloud.google.com/appengine/docs/standard/python/mapping-custom-domains)).

1.  [Enable billing](https://cloud.google.com/billing/docs/how-to/modify-project) for your GCP project. If you are running a production service, this is required since even a Person Finder with minimal usage doesn't fit in AppEngine's free quota. If you are running Person Finder for development or demo purpose, you can run it in the free quota by temporarily deleting app/cron.yaml before the next "uploading" step.

1.  Upload your code to AppEngine by this command. Replace my-app-id with the project ID of your application just created:

        gcloud app deploy app/app.yaml --project <my-app-id> --no-promote

    Now, your Person Finder is available at: https://my-app-id.appspot.com/

1.  If this is the first time to run Person Finder on the AppEngine app, click [Setup datastore] button on the top of the page.

1.  If you are running a production service, you need a bit more configuration before publishing your service. Proceed to [[DeploymentGuide]] for details.

Some tips:

* To allow other people to access the admin page of your Person Finder ( http://my-app-id.appspot.com/global/admin ), add them to the admin of your AppEngine application.

<table><thead><th> <a href='DeveloperGuide'>« back to DeveloperGuide</a> </th></thead><tbody>

<h2>Step 7. (optional) Enable Google Cloud Storage</h2>

This step is required only if you want to enable a feature to export records as CSV from a web UI (http://**my-app-id**.appspot.com/**repo**/api/import). Note that the feature only works on a remote App Engine app, not on a local dev app server.

1. Activate the default Cloud Storage bucket for your app by:
   * Click Create under Default Cloud Storage Bucket in the [App Engine settings page](https://console.cloud.google.com/appengine/settings) for your App Engine project ([details](https://cloud.google.com/appengine/docs/standard/python/googlecloudstorageclient/setting-up-cloud-storage#activating_a_cloud_storage_bucket)).
1. Add the service account of you App Engine app (**my-app-id**@appspot.gserviceaccount.com) as a project editor in the [IAM settings page](https://console.cloud.google.com/iam-admin/iam) for your App Engine project.
1. [Enable Cloud Storage API](https://console.developers.google.com/apis/api/storage-api.googleapis.com/overview) for your App Engine project.

It may take a few minutes for the settings to take effect.
