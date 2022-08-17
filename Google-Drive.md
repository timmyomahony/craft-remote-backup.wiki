Google Drive is one of the more difficult providers to configure. You need to enable the "Drive API" via the Google Cloud Console (which may require setting up an account and adding payment details) and then go through the OAuth flow to allow Remote Backup access to your Google Drive. 

## Setup

To use Google Drive, first make sure to install the official PHP SDK [`google/apiclient:^2.0`](https://github.com/googleapis/google-api-php-client):

```sh
composer require google/apiclient:"^2.0"
```

## Setup Google Drive

Go the [developer documentation](https://developers.google.com/workspace/guides/create-project) for details on how to get access to the Drive API.

Here's a brief rundown:

[First create a project in Google Cloud Console](https://developers.google.com/workspace/guides/create-project)

[Enable the "Drive API"](https://developers.google.com/workspace/guides/enable-apis)

Then go to "credentials" and "create credentials":

[[images/google-1.png]]

Select "OAuth Client ID":

[[images/google-2.png]]

Select "Web application":

[[images/google-3.png]]


[[images/google-4.png]]


Make sure to add the redirect URL. This should look like:

```sh
https://craft-4-plugins-test.ddev.site/admin/remote-backup/google-drive/auth-redirect
```

Where `craft-4-plugins-test.ddev.site` matches the hostname of the server you are backing up from. For example, if you want to use this in production, this should be domain to your production site.

[[images/google-5.png]]

Make sure to download the JSON file. It should look something like this:

[[images/google-6.png]]

## Configure Remote Backup

We now need to add our credentials to Remote Backup. The easiest way to do this is to open the `credentials.json` that you downloaded from the previous step and add the values your project's `.env` file:

```sh
GOOGLE_DRIVE_CLIENT_ID="..."
GOOGLE_DRIVE_CLIENT_SECRET="..."
GOOGLE_DRIVE_REDIRECT_URL="https://craft-4-plugins-test.ddev.site/admin/remote-backup/google-drive/auth-redirect"
GOOGLE_DRIVE_PROJECT_NAME="..."
```

- `GOOGLE_DRIVE_CLIENT_ID` is the `client_id` from the `credentials.json`
- `GOOGLE_DRIVE_CLIENT_SECRET` is the `client_secret`
- `GOOGLE_DRIVE_CLIENT_SECRET` is the `project_id`
- `GOOGLE_DRIVE_REDIRECT_URL` is the URL that Google will redirect back to after OAuth is complete. The only change you should make here is the port. I'm using MAMP which runs all my local projects on 8888. The host and path must match the above example.

Now open the Remote Backup setting page and connect these environment variables:

[[images/Screenshot 2020-05-17 at 14.24.40.png]]

## Authenticate via OAuth

Click the "Authenticate with Google Drive" button down the bottom of the settings page. This will bring you to an another auth page. Hit "authenticate":

[[images/Screenshot 2020-05-17 at 14.25.50.png]]

This will take you to Google to start the OAuth flow.

[[images/Screenshot 2020-05-17 at 14.28.39.png]]

You should be returned to the `/admin/remote-backup/google-drive/auth-redirect` path which should display a success message:

[[images/Screenshot 2020-05-17 at 14.44.52.png]]

In the background, a new token file has been saved to `storage/remote-backup/google-drive-remote-backup-token.json` which will be used to connect to Google Drive.

## Folder Configuration

You can configure the folder within your Google Drive to send backups using the "Google Drive Folder ID" setting.

[[images/Screenshot 2020-05-17 at 15.14.29.png]]

This can be:

- a folder within your personal Google Drive
- a team drive
- a folder within a team drive

To configure this, you need to get the ID of the folder you want to use. The easiest way to do this is to log in Google Drive and navigate to the folder you want to use. Then grab the ID from the URL bar:

[[images/Screenshot 2020-05-17 at 14.20.51.png]]

## Troubleshooting

If you are encountering errors, first check your credentials. After that, have a look in `storage/logs/web.log` for errors. Usually these issues are related to credentials or folder paths. If you're still having trouble, [please leave an issue](https://github.com/weareferal/craft-remote-backup/issues) and we'll follow up asap.