## API Key Creation

This page outlines how to create your own set of API keys for use with the YT Music add-on.

1. Sign in at https://console.developers.google.com/

**NOTE:** `youtube.com/activate` and `google.com/device` go to the same place.

## Configure the Add-on

The final step is to add your keys to the YT Music add-on, this can be done using one of the following methods.

##### Method 1 - Using the Oauth method:
Configure the add-on:
- `Settings -> API -> Use OAuth` = ENABLED
- `Settings -> API -> API Client Id` = CLIENT ID HERE
- `Settings -> API -> API Client Secret` = CLIENT SECRET HERE

##### Method 2 - Using Cookie Data instead of OAuth:
If OAuth authentication is disabled in the settings, on first run it will ask for a headers file with cookie data from your web session. The plugin will accept either 'raw header files' or 'JSON files'.

Please follow this guide [https://ytmusicapi.readthedocs.io/en/lat...on-headers](https://ytmusicapi.readthedocs.io/en/0.21.0/setup.html#authenticated-requests)

See the two points below for further guidance:

### Creating a JSON file
JSON File template:
```sh
{
    "Cookie": "xxxx",
    "X-Goog-Visitor-Id": "yyyy",
    "origin": "https://music.youtube.com"
}
```
Create the JSON file manually as described in [Manual file creation](https://ytmusicapi.readthedocs.io/en/0.21.0/setup.html#manual-file-creation).

### Using the raw headers
Copy the request headers to a plain text file as described in [Copy authentication headers](https://ytmusicapi.readthedocs.io/en/0.21.0/setup.html#copy-authentication-headers).

## Restart Kodi

## Sign In

During the add-on Sign in process you'll be asked to `Connect a device`.

The first time you `Connect a device`, you will be prompted with:
```
This app isn't verified
This app hasn't been verified by Google yet. Only proceed if you know and trust the developer.
```

From there clicking `Advanced` and `Go to <your project name> (unsafe)` allows you to complete the process.

**Note:** <br/>
If you are unable to complete this, you may also need to enable "Less secure app access" which is disabled by default. <br/>
Once logged into your Google account, visit https://myaccount.google.com/lesssecureapps