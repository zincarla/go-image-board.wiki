
### Configuration File
When you run Go! ImageBoard for the first time, the application will generate a new config file for you. This config file is JSON formatted and contains various configuration options. This file must be configured in order for Go! ImageBoard to be usable.

* **DBName**
Name of the database the imageboard should use
* **DBUser**
Account to use when communicating with the database
* **DBPassword**
Password to the account for communicating with the database
* **DBPort**
Port for the database (Default for MySQL is 3306)
* **DBHost**
Server name hosting the imageboard database
* **ImageDirectory**
If running in a container, this can be left at default. This is the directory that uploaded images should be saved to. Keep in mind, you should have a folder named "thumbs" in this one if you want the server to generate thumbnails. This is recommended as it will save bandwidth
* **Address**
Address the imageboard should listen for connections on. Default is :8080
* **ReadTimeout**
Read timeout for connections. Defaults are likely fine for this setting.
* **WriteTimout**
Write timeout for connections. Defaults are likely fine for this setting.
* **MaxHeaderBytes**
Maximum bytes allowed in a request header.
* **SessionStoreKey**
This is the key to your cookie store. This will be randomly set when you first run the imageboard
* **HTTPRoot**
Local directory containing the http files. You should not need to configure this if running in a container.
* **MaxUploadBytes**
Maximum file size in bytes that may be uploaded
* **AllowAccountCreation**
If true, anyone may make an account on your image board. Otherwise accounts would have to be created manually. If you want to be the only person allowed to upload images to your board, you could leave this to false.
* **MaxThumbnailWidth**
Maximum width for generated thumbnails. Smaller sizes will save bandwidth but progressively look worse, especially on mobile.
* **MaxThumbnailHeight**
Maximum height for generated thumbnails. Smaller sizes will save bandwidth but progressively look worse, especially on mobile.
* **DefaultPermissions**
Default permissions granted automatically to new accounts
* **UsersControlOwnObjects**
If true, the permission system is bypassed if a user is attempting to edit their own contributions.