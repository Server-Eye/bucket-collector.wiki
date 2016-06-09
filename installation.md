# Installation

Go to the [realeases](https://github.com/Server-Eye/bucket-collector/releases) and download the correct version for your system. 
Unpack the archive in the folder you want the bucket-collector to run in and start the application. Follow the instructions on screen to configure your bucket-collector.


You can also use the following startup-command: `bucket-collector.exe ./ [FLAGS]`

Flags:

* `-d, --development`: Starts the application in development mode, which enables additional logging.
* `-t, --test`: Starts the application in testmode. Loads bucketmessages from ./debug instead of the bucket-api.
* `-r, --reactionDataDir [path]`: Set the path where the raction-data is saved.
* `-b, --bucketDataDir [path]`: Set the path where the runtime-data is saved.
* `-L, --logDir [path]`: Set the path where the logfiles are saved.