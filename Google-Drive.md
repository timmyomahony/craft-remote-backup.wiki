Google Drive is one of the more difficult providers to configure. You need to go through the OAuth flow to allow Remove Backup access to your Google Drive. 

## Setup

To use Google Drive, first make sure to install the official PHP SDK [`google/apiclient:^2.0`](https://github.com/googleapis/google-api-php-client):

```sh
composer require google/apiclient:"^2.0"
```