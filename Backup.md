Backup as it name suggests provides functionality to backup my Home Assistant system. I use the Autobackup integration which provides all the functionality needed. ([Link to Github](https://github.com/jcwillox/hass-auto-backup)). This allows you to define time patterns for backups and what to backup. In mine I have generally followed the recommendations of the author, a partial backup every 6 hours, this takes care of any changes I make to code. A Daily backup which is kept for 7 days and finally a weekly backup which is kept for 28 days. This ensures there is always a backup available for any disasters that may occur

**AUTOMATIONS**

None yet. 

**SCRIPTS**

**sonos_all:** 

Link speakers in Dining Room, Lounge, Kitchen, Garage and Master Bedroom to allow announcements throughout the house. 

**sonos_leave**

Unlink those speakers linked in sonos_all. Utilised after the announcement has been completed to return the speakers to independent operation. 

**FUTURE**

Look at utilising common scripts for making announcements which the individual automations supply a variable that contains the announcement. This would reduce the complexity of some of my automations which contain a lot of repeated code. 

**OTHER**

Commented out scripts are test scripts put together when experimenting with the capabilities of the SONOS integration. The importance of delays introduced became apparent here, when making announcements or unjoining it is important to include sufficient delay between commands as Home Assistant does not wait for the announcement to complete before executing the next command. This was poorly understood by me and led to a frustrating experiemntal period figuring this out. 
