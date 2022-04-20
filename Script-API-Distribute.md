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

* [Distribute over Mail](https://github.com/AnalyticsGate/AGR-Cloud-Setups/wiki/Script-API-Mail)
* [Distribute to Filesystem](https://github.com/AnalyticsGate/AGR-Cloud-Setups/wiki/Script-API-File)
* [Distribute over FTP](https://github.com/AnalyticsGate/AGR-Cloud-Setups/wiki/Script-API-Ftp)
* [Send a status message with a Messenger](https://github.com/AnalyticsGate/AGR-Cloud-Setups/wiki/Script-API-Messenger) (at the time Teams or Slack )
