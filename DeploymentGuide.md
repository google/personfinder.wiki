# How to set up your own instance of Person Finder #

## Introduction ##

Google's instance of Person Finder runs at https://google.org/personfinder, but you can also use the source code to set up your own completely independent instance.  In order to deploy Person Finder at a new URL for the first time, you need to create a new App Engine app, push the code to it, and then carry out a few configuration steps.

## Step 1-6. Run Person Finder on AppEngine ##

First, follow [[GettingStarted]] page up to Step 6. Step 3 and 4 are optional for deployment, but they are still recommended to make sure that you have set up your environment correctly.

## Step 7. Configure the app for production service ##

In the instructions below, replace `my-app-id` with your GCP project ID.

1. Visit https://my-app-id.appspot.com/global/admin , review the **global settings** and change them if necessary, and click [Save these settings].

1. Click the top left icon of the page above to open the menu, and click [Create new repository]. Input a repository name and click [Create].

1. Review the **repository-specific settings**, change them if necessary, and click [Save these settings].

1. Set some more global configs via a command line tool.

    **TODO: Move these to the admin page.**

    1. Run this in your `pf` directory:

            tools/console my-app-id.appspot.com

    1. Set global configs in the following table. e.g., To set config `captcha_private_key` to `xyz123`, input this in the command line tool:

            config.set(captcha_private_key=u'xyz123')

        Input like this for boolean configs:

            config.set(enable_sms_record_input=True)

        You can check the current config by e.g.:

            config.get('captcha_private_key')

| Config name | Description |
|-|-|
| amp_analytics_id | Required if you want to enable Google Analytics for AMP version of your Person Finder. See https://developers.google.com/analytics/devguides/collection/amp-analytics/ |
| analytics_id | Required if you want to enable Google Analytics for your Person Finder. See https://www.google.com/analytics/ for how to use Google Analytics and to get an an analytics ID. |
| captcha_secret_key | Required. See https://developers.google.com/recaptcha/docs/v3 |
| captcha_site_key | Required. See https://developers.google.com/recaptcha/docs/v3 |
| enable_sms_record_input | Optional. Set this to True to allow to add a person record via SMS. Note that you need a special setup to enable SMS interface. |
| jp_mobile_carrier_redirect | Optional. Set this to False unless you are running google.org/personfinder. |
| maps_api_key | Required to enable Google Maps integration. See https://developers.google.com/maps/documentation/javascript/get-api-key |
| privacy_policy_url | Required. Provide URL of the privacy policy of your organization. |
| tos_url | Required. Provide URL of the terms of services of your organization. You can use `%(lang)s` in the URL which is replaced by ISO 639-1 language code e.g., "https://www.google.com/policies/terms/?hl=%(lang)s" |
| translate_api_key | Required to enable the use of Google Translate to provide translation of notes. See https://cloud.google.com/translate/docs/ |
