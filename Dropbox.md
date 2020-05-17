To use Dropbox, first install the unofficial PHP SDK `kunalvarma05/dropbox-php-sdk`:

```bash
composer require kunalvarma05/dropbox-php-sdk
```

## Create Dropbox App

Login to Dropbox and go to [the developer page](https://www.dropbox.com/developers):

[[images/Screenshot 2020-05-16 at 19.18.11.png]]

Create a new app, selecting the "Dropbox API". Then choose "App Folder" for the type of access you need. Finally name your app "Craft Remote Backup" (or whatever you want):

[[images/Screenshot 2020-05-16 at 19.10.57.png]]

On the next page, first note down your "App Key" and "App Secret":

[[images/Screenshot 2020-05-17 at 11.33.48.png]]

Then go to the "Oauth2" section and generate a new access token:

[[images/Screenshot 2020-05-16 at 19.11.49.png]]

This allows us to access the app without having to go through the OAuth flow.

## Create Environment Variables

Configure Remote Backup to use the new Access Token. The best way to do this is to create a `.env` in your project and add the following variables:

```sh
DROPBOX_APP_KEY="..."
DROPBOX_APP_SECRET="..."
DROPBOX_ACCESS_TOKEN="..."
```

Then reference these in the Remote Backup settings page:

[[images/Screenshot 2020-05-17 at 11.40.29.png]]

