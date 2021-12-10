# v2.0.3
* Support for large files with web workers and ReadableStreams.
* Tus client without skynet-js.

# v2.0.2
* Introduced web workers for encryption and decryption.
* Changed default encryption size to Xchacha20poly1305_256MB.
* Refactoring and fallback if there is no webworker.
* Messages with a unique key.

# v2.0.1
* Once you are logged with a MySky account, buckets can be pinned/unpinned from shared links.
* Share button moved from the header to the bucket.
* Share button is rendered also for read-only links.
* Share bucket modal displays bucket link in a separate textarea.
* Bugfix: [MySky bucket edited without MySky session](https://github.com/kamy22/skytransfer/issues/115).

# v2.0.0
* Buckets for managing content like never before.
* Buckets information: name and description (can be edited).
* **[Breaking change]** New file encryption with **xchacha20poly1305**.
* User account with MySky managed in Redux state.
* Bucket keys managed in Redux state (no need for reloading the page during bucket switch).
* **[Breaking change]** File data structures reflect SkyStandards.
* Redirect old SkyTransfer links to the legacy version so users don't lose access to previously uploaded files.
* Webpack.
* New design.
