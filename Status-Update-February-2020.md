Previous Update: [October 2019](https://github.com/ampproject/wg-caching/wiki/Status-Update-October-2019)

## What was accomplished

### Signed Exchanges

* **AMP Packager Version 3.0 [release](https://github.com/ampproject/amppackager/pull/386).** Google currently supports v1 - v3, but would prefer to increase the minimum supported version soon. Includes:
  * bug fixes
  * **[ACME certificate management](https://github.com/ampproject/amppackager/pull/361/files) in AMP Packager.** Labelled experimental currently.
  * self-signed certs in development mode
  * health check endpoint
* **Attendance at IETF 106**. Discussed the Signed Exchange specification at the Birds of a Feather.
* **Released [SXG nginx module](https://github.com/google/nginx-sxg-module).** Accepted into the nginx debian distribution.
* **Progress on web packager and as a web server.** Incomplete, expect completion by next status update.

### AMP Validator

* Provided analysis into CSS usage distribution in the AMP Cache to contribute to discussion about how to help publishers manage the CSS byte limit.
* **Completed C++17 html parser implementation.** Still working through the release process inside Google before adding this to [github repo](https://github.com/ampproject/amphtml/tree/master/validator/htmlparser)
* **Java AMP Validator implementation [contributed](https://github.com/ampproject/amphtml/tree/master/validator/java)**.

### AMP Cache

* Draft plan in progress for [disentangling cache domain](https://github.com/ampproject/wg-caching/issues/13) from publisher runtime.
* AMP Cache now provides image blurring on AMP documents as a placeholder until image network load.
* Rewrite of the [AMP Cache URL Format doc](https://amp.dev/documentation/guides-and-tutorials/learn/amp-caches-and-cors/amp-cache-urls/) to describe more accurately the way URLs are formed on the AMP cache.
* [I2I for changes to AMP Cache URLs](https://github.com/ampproject/amphtml/issues/26205) for a small fraction of origins to improve readability.

## What's next

### Signed Exchanges

* Cloud-native implementation and deployment instructions for the AMP Signed Exchange Packager.
* Attend IETF 107.

### AMP Validator

* [Open Source](https://github.com/ampproject/amphtml/tree/master/validator/htmlparser) the C++17 implementation for use by AMP Email providers, AMP Caches, etc.
* Implement validator changes for on publisher self-hosting of AMP Javascript.
* Relax CSS byte limit.

### AMP Cache

* Implement I2I for improved [AMP Cache URLs](https://github.com/ampproject/amphtml/issues/26205).
* Share draft plan for disentangling AMP Cache Domain from Google.
* Explore ways in which the AMP Cache can reduce the runtime validation requirements for Mustache Templates. [#26544](https://github.com/ampproject/amphtml/issues/26544)
