This is the home page for Roadmap's API - which provides programmatic access to your [Roadmap](http://www.ppmroadmap.com) account data.

The API is in **public beta** and is presently at **v1.2**.  Early-adopters can begin to learn and exercise the API.

### Enabling the API

The API must be enabled before it can be used.  It is enabled within Roadmap as follows:
* (Requires admin privilege)
* Go to [Settings > Third Party Connections](https://app.ppmroadmap.com/ThirdPartyConnections.aspx)
* Click the *Enable API* button

![](https://app.ppmroadmap.com/app_themes/uservoiceimages/api-wiki-enable-api.png)

### Obtaining an identity token

Once the API is enabled, Roadmap users can obtain an identity token.

Roadmap's API requires this token for authentication. The API will authenticate the user and run on behalf of the user (and according to their privileges).

Obtain a token within Roadmap as follows:
* Go to your [Account](https://app.ppmroadmap.com/Account.aspx) page
* Under the **Roadmap Identity Token** heading, click *show token*
* (The token can be copied/pasted)

![](https://app.ppmroadmap.com/app_themes/uservoiceimages/api-wiki-identity-token.png)

### API authentication using your token

Now we get a tad more technical. Roadmap's API uses **Basic Authentication** over SSL.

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

Use [issues](https://github.com/getroadmap/roadmap-api/issues) to report bugs, etc, (free) GitHub user account required.