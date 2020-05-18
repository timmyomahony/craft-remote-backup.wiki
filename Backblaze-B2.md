Backblaze is relatively easy to set up. You need to get the "master" credentials (their naming of these credentials is a little confusing) to you account then create a new bucket to store your backups.

## Setup

To use Backblaze, first install the unofficial Backblaze PHP SDK [`gliterd/backblaze-b2`](https://github.com/gliterd/backblaze-b2):

```sh
composer require gliterd/backblaze-b2:^1.3.0
```

## Configure Backblaze

Login to your Backblaze account and make sure you have enabled B2 storage in your `My Account > My Settings`:

[[images/Screenshot 2020-04-26 at 18.26.22.png]]

## Create Master Key ID and App ID

This is a little bit confusing. To talk to the Backblaze B2 API we need a key pair. There are two types of key pairs you can create with Backblaze: 

- a *master* key pair or 
- an *application* keypair.

The latter application keypair gives you more control, but the PHP SDK library only supports the former master keypairs.

To add to the confusion the term "master key id" and "master app key id" are new terms that Backblaze are using for what was previously called an "account id" and "master key".

Go to the "App Keys" section in the Backblaze dashboard. You'll need to generate a new master keypair as the key id is only visible once:

[[images/Screenshot 2020-04-26 at 19.19.26.png]]

So here:

- "keyID" = Our master key id
- "applicationKey" = Our master application key

We'll use these values to configure Remote Backup so jot them down as the application key won't be visible again.

Here is more info on the master keypair:

- https://help.backblaze.com/hc/en-us/articles/360022330274-Locating-the-Master-Application-Key-and-Master-Application-Key-ID-Pair

## Create a Bucket

Next we'll create a bucket to hold our backups. Go to the "buckets" sidebar menu item:

[[images/Screenshot 2020-04-26 at 19.28.11.png]]

And create a new **private** bucket:

[[images/Screenshot 2020-04-26 at 19.28.19.png]]

It should look like this:

[[images/Screenshot 2020-04-26 at 19.28.31.png]]

Take note of the bucket name as we'll be using it in the next step.

## Create Environment Variables

We now need to configure Remote Backup to use our bucket. The best way to do this is to create some environment variables in our Craft project's `.env` file:

```
BACKBLAZE_B2_MASTER_KEY_ID="..."
BACKBLAZE_B2_MASTER_APP_KEY="..."
BACKBLAZE_B2_BUCKET_NAME="feral-backups"
BACKBLAZE_B2_BUCKET_PATH="craft-backups/craft-test"
```

And then reference these in the settings page of Remote Sync:

[[images/Screenshot 2020-05-17 at 23.53.02.png]]

Alternatively you can just enter these values directly into the input boxes, but this means these values will be committed to your `projects.yaml` file.

You should now be ready to start creating backups.

## Optional Bucket Folder Path

[[images/Screenshot 2020-05-17 at 23.49.29.png]]

You can add an optional folder path within your bucket to save backups. Make sure the path doesn't beging or end with a slash and also only contains letters, numbers and `-`/`_`:

Valid examples:

- `project-xyz/backups`
- `my-backups`

Invalid example:

- `Project XYZ/backups`
- `/project-xyz/backups`
- `/my-backups`
- `my-backups/`

## Troubleshooting

If you are encountering errors, first check your credentials. After that, have a look in `storage/logs/web.log` for errors. Usually these issues are related to credentials or folder paths. If you're still having trouble, [please leave an issue](https://github.com/weareferal/craft-remote-backup/issues) and we'll follow up asap.