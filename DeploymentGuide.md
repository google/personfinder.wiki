# How to set up your own instance of Person Finder #

**TODO: Update instruction here because it's partially outdated.**

## Introduction ##

Google's instance of Person Finder runs at http://google.org/personfinder, but you can also use the source code to set up your own completely independent instance.  In order to deploy Person Finder at a new URL for the first time, you need to create a new App Engine app, push the code to it, and then carry out a few configuration steps.

## Details ##

In order to deploy on appspot.com you'll need an application id.  You can create one at https://appengine.google.com/.  On the application create page (https://appengine.google.com/start/createapp) you can pick the application identifier (appid) and set some other options.  In particular we recommend picking "High Replication" under storage options.

Check out the source code, and then change the application field in app.yaml to your new application ID.

Once that's configured, you can upload the code for the new application.  From the root directory you can use the gae tool to perform an upload:
```
tools/gae update app
```

You can access your new release at: http://application-id.appspot.com

Once the application is up and running, you should use the console application to set some basic configuration values.

```
./tools/console application-id.appspot.com
```

From the console you'll need to create the first repo:
```
 Repo(key_name='test').put() 
```

Once thats done, new repos can be created from the admin page at https://application-id.appspot.com/global/admin .

Next, set global configs in the following table. For those available in the admin page, configure them in https://application-id.appspot.com/global/admin . For others, use the console above. e.g., To set config `captcha_private_key` to `xyz123`, input this in the console:

```
config.set(captcha_private_key=u'xyz123')
```

Here is an example of a boolean config:

```
config.set(enable_sms_record_input=True)
```

| Config name | Config name in the admin page | Description |
|-|-|-|
| amp_analytics_id | n/a | Required if you want to enable Google Analytics for AMP version of your Person Finder. See https://developers.google.com/analytics/devguides/collection/amp-analytics/ |
| analytics_id | n/a | Required if you want to enable Google Analytics for your Person Finder. See https://www.google.com/analytics/ for how to use Google Analytics and to get an an analytics ID. |
| brand | Branding | Required. See the admin page. |
| captcha_secret_key | n/a | Required. See https://developers.google.com/recaptcha/docs/v3 |
| captcha_site_key | n/a | Required. See https://developers.google.com/recaptcha/docs/v3 |
| enable_sms_record_input | n/a | Optional. Set this to True to allow to add a person record via SMS. Note that you need a special setup to enable SMS interface. |
| jp_mobile_carrier_redirect | n/a | Optional. Set this to False unless you are running google.org/personfinder. |
| maps_api_key | n/a | Required to enable Google Maps integration. See https://developers.google.com/maps/documentation/javascript/get-api-key |
| notification_email | Notification email | Optional. See the admin page. |
| privacy_policy_url | n/a | Required. Provide URL of the privacy policy of your organization. |
| tos_url | n/a | Required. Provide URL of the terms of services of your organization. You can use `%(lang)s` in the URL which is replaced by ISO 639-1 language code e.g., "https://www.google.com/policies/terms/?hl=%(lang)s" |
| translate_api_key | n/a | Required to enable the use of Google Translate to provide translation of notes. See https://cloud.google.com/translate/docs/ |
| unreviewed_notes_threshold | Unreviewed notes threshold | Optional. See the admin page. |
