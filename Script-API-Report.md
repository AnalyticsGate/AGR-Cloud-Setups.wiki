# Report Settings
## general

**Description**

Here you can control the general behavior of Analytics Gate Reporting.

**Example**

    general:
    {
	    timeout: 1200
	    autoFitTables: true
    }

## template

**Description**

This parameter is used to configure the settings for the template.

**Required:** Yes (But not in Alerting Mode)

**Example**

    template: 
    {
        input: content:///ExecutiveDashboard.xlsx
    	output: ='Report_'&only(Region)&'_Demo.pdf'		
    	selections:[
            {
                type: static
                name: Fiscal Year
                values: 2020
            }
            {
                type: dynamic
                name: Region
            }
    	]
    }

## distribute

**Description**

This parameter contains a flexible JSON script. it can be different depending on the delivery type. 

**Example**

       distribute:
        {
        	file:
        	{
            	active: false
        		target: lib://demolib/output
        		mode: DeleteAllFirst
        	}
        	hub: 
        	{
            	active: true
        		mode: Override
        	}
        }

## connections

**Description**

The already existing connections to Qlik are stored here. This parameter is controlled by Reporting.

**Required:** Yes