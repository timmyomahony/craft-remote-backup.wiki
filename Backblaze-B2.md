To use Backblaze, first make sure to install the unofficial Backblaze PHP SDK [`gliterd/backblaze-b2`](https://github.com/gliterd/backblaze-b2):

```sh
composer require gliterd/backblaze-b2
```

## Configure Backblaze

Login to your Backblaze account and make sure you have enabled B2 storage in your `Account > Settings`

## Create Master Key ID and App ID

This is a little bit confusing. To talk to the Backblaze B2 API we need a key pair. There are two types of key pairs you can create with Backblaze: a master key pair or an application keypair. The latter application keypair gives you more control, but PHP SDK library only supports the former master keypairs. To add to the confusion the term "master key id" and "master app key id" are new terms for what was previously called an "account id" and "master key".

Go to the "App Keys" section in the Backblaze dashboard. You'll need to generate a new master keypair as the key id is only visible once:



https://help.backblaze.com/hc/en-us/articles/360022330274-Locating-the-Master-Application-Key-and-Master-Application-Key-ID-Pair

## Create Environment Variables

```
BACKBLAZE_B2_KEY_ID=""
BACKBLAZE_B2_KEY_APP_ID=""
BACKBLAZE_B2_BUCKET_NAME="timmyomahony-test"
BACKBLAZE_B2_BACKUP_PREFIX="craft-backups/craft-test"
```