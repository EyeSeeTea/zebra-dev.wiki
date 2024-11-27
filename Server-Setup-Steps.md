From an app point of view, the following steps need to be run on server instance. 


Note : These steps should be done after the DHIS and metadata setup is done.

# 1. Setup metadata sync 
Zebra uses Metadata Sync App to sync events between EIDSR instance and Zebra instance. 

The EBS and IBS tracker programs in EIDSR instance is mapped to Zebra Alerts in Zebra instance. 

1. Instance white listing : The Zebra instance should be added to whitelist in the EIDSR instance.
> > In the EIDSR Instance, go to system settings app
> > Go to "Access" menu on left nav bar
> > Add "https://metadata.eyeseetea.com" to the CORS whitelist
> > ![Screenshot 2024-11-27 at 10 44 58 AM](https://github.com/user-attachments/assets/1f7f1fc5-27c1-43bd-99aa-18b5f0912453)

### Add instance settings


Metadata mapping for EBS and IBS program
Rule creation
Scheduler setup
Scheduler script setup
Maps:
Custom map
Legends
DHIS Configurations
continuous analytics
default starting page
Testing

***

***
