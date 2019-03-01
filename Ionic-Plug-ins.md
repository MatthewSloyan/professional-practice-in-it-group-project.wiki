Several plug-ins were used to aid in the development of our application and to implement certain features and functionality. 
The plug-ins used throughout the project were: the FileChooser, FileTransfer, FileOpener, and Camera plug-ins. 

### How they work
The application (the host) provides services which the plug-in can use, including a way for plug-ins to register themselves with the host and a protocol for the exchange of data with plug-ins. Plug-ins depend on the services provided by the host and do not usually work by themselves. Conversely, the host application operates independently of the plug-ins, making it possible for end-users to add and update plug-ins dynamically without needing to make changes to the host application. Many plug-ins are available to the public and are several different applications and services such as Chrome, Twitter, Twitch.tv. reddit, etc.

***

### FileChooser
This plug-in allows the user to select a file on their device, and returns the file's URI (a string of characters used to identify a resource on a computer network).
<br>

**Install**

`npm install @ionic-native/file-chooser`
<br>

**API**

`fileChooser.open(filter, successCallback, failureCallback); // with mime* filter`

`fileChooser.open(successCallback. failureCallback); // without mime* filter`

_*Multipurpose Internet Mail Extensions_
<br>

**Filter (Optional)**

`{ "mime": "application/pdf" }  // text/plain, image/png, image/jpeg, audio/wav etc`
<br>

The success callback gets the uri of the selected file:

`fileChooser.open(function(uri) {
  alert(uri);
});`

***

### FileTransfer
This plug-in allows the user to upload and download files. The FileTransfer object provides a way to upload files using an HTTP multi-part POST or PUT request, and to download files.
<br>

**Install**

`npm install @ionic-native/file-transfer`

**Properties**

* **onprogress**: Called with a ProgressEvent whenever a new chunk of data is transferred. (Function)

**Methods**

* **upload**: Sends a file to a server.
* **download**: Downloads a file from server.
* **abort**: Aborts an in-progress transfer.

**_upload_**

**Parameters:**

* **fileURL:** Filesystem URL representing the file on the device or a data URI. For backwards compatibility, this can also be the full path of the file on the device.
* **server:** URL of the server to receive the file, as encoded by `encodeURI()`.

******TO BE FINISHED******
***
### FileOpener
This plug-in will open a file on your device file system with its default application.
<br>

**Install**

`npm install @ionic-native/file-opener`
<br>

