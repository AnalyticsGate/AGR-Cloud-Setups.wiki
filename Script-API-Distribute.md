# Distribute Settings

## Distribute

**Description**

This parameter contains a flexible JSON script. it can be different depending on the delivery type. The following delivery types are listed below.

**Example**

    "distribute": 
    {
	    "file": 
	    {
	        "active": "true",
	        "mode": "DeleteAllFirst",
	        "target": "lib://MYLIBFOLDER/Folder"
	    }
    }

* [Distribute over Mail](./mail.html)
* [Distribute to Filesystem](./file.html)
* [Distribute over FTP](./ftp.html)
* [Send a status message with a Messenger](./messenger.html) (at the time Teams or Slack )
