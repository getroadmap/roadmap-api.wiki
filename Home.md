This is the home page for Roadmap's API - which gives you programmatic access to your [Roadmap](http://www.ppmroadmap.com) account data.

The API is in **public beta**.  Early-adopters can request an API token and begin to learn/exercise the API.

### Obtaining an API token

Roadmap's API requires an API token for authentication. If you're a Roadmap user with a Roadmap login, you can obtain an API token that allows you to authenticate to the API. Please go to [Roadmap Support](https://ppmroadmap.uservoice.com) and click **Contact support** (below the search field) to request your token. (After the beta period, you will be able to self-manage tokens.)

### API authentication using your token

Roadmap's API uses **Basic Authentication** over SSL.

For each API request, an HTTP "Authorization" header must be passed-in. It will look something like this:

`Authorization: Basic QTBCMEMwRDBFMEYwOlA=`

The characters after the "Basic" keyword are a "username:password" string that's Base64 encoded.
* username is your API token
* password can be anything - the API presently ignores this - your API token is the mathematically-complex string used for authentication

**Example**

Let's say your API token is "A1B2C3", and that you're going to use "P" as your password (which again is ignored). You will construct the string "A1B2C3:P" and Base-64 encode it; giving you the result "QTFCMkMzOlA=".  Now you'll pass this HTTP header into your Roadmap API request:

`Authorization: Basic QTFCMkMzOlA=`

### Method-level API documentation

[Method-level API documentation](https://api.ppmroadmap.com/help) here!

### To report API issues

Use [issues](https://github.com/getroadmap/roadmap-api/issues) to report bugs, etc (GitHub account required).
