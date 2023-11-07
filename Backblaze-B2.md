> ⚠️ **Documentation has moved**
> 
> The documentation for this plugin has moved to its own dedicated website: [https://craft-plugins.timmyomahony.com/remote-backup](https://craft-plugins.timmyomahony.com/remote-backup). Please go there for up-to-date configuration guides.

---

Backblaze B2 is easy to set up. You need to create a new bucket and generate credentials for that bucket.

## Setup

Backblaze B2 implements the AWS S3 SDK exactly, so we can use the same PHP SDK that we would use for an AWS connection. 

Therefore, go get started install  [the official AWS PHP SDK](https://github.com/aws/aws-sdk-php):

```sh
composer require aws/aws-sdk-php:^3
```

## Configure Backblaze

Login to your Backblaze account and make sure you have enabled B2 storage in your `My Account > My Settings`:

[[images/Screenshot 2020-04-26 at 18.26.22.png]]

### Create Bucket

Create a new bucket:

[[images/Screenshot 2020-07-12 at 18.35.09.png]]

Making sure it's marked "**private**." When created, take note of the region as we'll need to add this to our settings:

[[images/Screenshot 2020-07-12 at 18.36.32.png]]

Take now of the bucket name as we'll be using it in the next step.

### Create an App Key

Now go to `App Keys` in the sidebar and click "Add a New Application Key".

Bear in mind that Backblaze offers two key types when programmatically accessing their API:

- a _master_ application key
- an application key

This is a bit confusing. The former _master_ application key gives access to everything. A non-master application key allows you to narrow down access to particular features instead.

**We want to use a regular application key, not a master key** (the Backblaze B2 API won't work with the PHP SDK if we use a master key)

[[images/Screenshot 2020-07-12 at 18.38.05.png]]

[[images/Screenshot 2020-07-12 at 18.39.38.png]]

- When adding the key, make sure to select the bucket you just created.
- Also make sure to click "Allow List All Bucket Names"

Once created, make sure to take note of these details as we'll be using them in the next step (and they don't appear again):

[[images/Screenshot 2020-07-12 at 18.41.06.png]]

## Configure Craft

We now need to configure Remote Backup to use our bucket. The best way to do this is to create some environment variables in our Craft project's `.env` file:

```
BACKBLAZE_B2_KEY_ID="..."
BACKBLAZE_B2_APP_KEY="..."
BACKBLAZE_B2_REGION_NAME="us-west-002" # don't include the "s3"
BACKBLAZE_B2_BUCKET_NAME="craft-backups"
BACKBLAZE_B2_BUCKET_PATH="mysite"
```

And then reference these in the settings page of Remote Backup:

[[images/Screenshot 2020-07-14 at 09.59.40.png]]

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

### Malformed Access Key ID

If you are noticing an error in the logs similar to:

```
2020-07-13 17:29:03 [-][1][-][trace][yii\base\InlineAction::runWithParams] Running action: weareferal\remotebackup\controllers\RemoteBackupController::actionListDatabases()
2020-07-13 17:29:04 [-][1][-][error][Aws\S3\Exception\S3Exception] exception 'Aws\S3\Exception\S3Exception' with message 'Error executing "ListObjects" on "https://craft-backup.s3.us-west-002.backblazeb2.com/?prefix=craft-remote-sync%2Fcraft-test&encoding-type=url"; AWS HTTP error: Client error: `GET https://craft-backup.s3.us-west-002.backblazeb2.com/?prefix=craft-remote-sync%2Fcraft-test&encoding-type=url` resulted in a `403 Forbidden` response:
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Error>
    <Code>InvalidAccessKeyId</Code>
    <Message>Malform (truncated...)
 InvalidAccessKeyId (client): Malformed Access Key Id - <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Error>
    <Code>InvalidAccessKeyId</Code>
    <Message>Malformed Access Key Id</Message>
</Error>
```

Make sure that you are using a regular app key and not the _master_ app key from your Backblaze account. To access Backblaze using the S3 PHP SDK you need to set up a specific app key that has access to your new bucket.