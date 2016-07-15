OpenShare contains fully-realized [Google Anaytics](https://developers.google.com/analytics/devguides/collection/analyticsjs/) and [Google Tag Manager] (https://developers.google.com/tag-manager/devguide) integrations.  This speeds deployment of your Google Analytics tracking to your social buttons and, with a full Tag Manager implementation, allows you to pass even deeper sharing information to Google Analytics or allows you to fire other types of marketing or analytics tags through Google Tag Manager dataLayer events.  

# Analytics Integration Types and Deployment #
OpenShare’s analytics integrations can automatically fire one or more of the following: Google Analytics Events, Google Anaytics Social Interactions, and Google Tag Manager DataLayer Messages.  These functions are called upon clicking of OpenShare sharing buttons.

This tracking can be deployed within the loading of the OpenShare script by passing a data attribute to the script call named “data-open-share-analytics”.  The value of the attribute determines the integration(s) loaded.
