From an app point of view, the following steps need to be run on server instance. 


Note : These steps should be done after the DHIS and metadata setup is done.

# 1. Setup metadata sync 
Zebra uses Metadata Sync App to sync events between EIDSR instance and Zebra instance. Install latest metadata sync app in EIDSR instance. Download the installation zip [metadata-synchronization.zip](https://github.com/EyeSeeTea/metadata-synchronization/releases/download/v2.20.0/metadata-synchronization.zip) (or whichever is the latest release)

The EBS and IBS tracker programs in EIDSR instance is mapped to Zebra Alerts in Zebra instance. 

1. Instance white listing 
> In the EIDSR Instance, go to system settings app
> Go to "Access" menu on left nav bar
> Add "https://metadata.eyeseetea.com" to the CORS whitelist
> ![Screenshot 2024-11-27 at 10 44 58 AM](https://github.com/user-attachments/assets/1f7f1fc5-27c1-43bd-99aa-18b5f0912453)

2. Add instance settings
> In the EIDSR Instance, go to Metadata Sync app
> Go to "Instance Settings" 
> Add new instance
> Add Zebra instance settings. The following is the example for dev instance setup. Change the URL and credentials to UAT/Prod accordingly.
> ![Screenshot 2024-11-27 at 10 53 23 AM](https://github.com/user-attachments/assets/38404be5-2a98-4d3d-9e03-b454433e3219)


3. Add instance settings
> In the EIDSR Instance, go to Metadata Sync app

> Go to "Instance Settings" 

> Select Zebra Instance and click on "Metadata Mapping"

> You can manually map each program, program stage, TEA, Data Element, Option from EIDSR to Zebra OR

> The following json contains the mapping for dev. The ids of program, program stage, TEA, Data Element, Option should be same between dev and  UAT/Prod instances. Find the appropriate mapping key in datastore(metadata-synchronization/mappings-<Id>) and replace the json.

> [metadata-mappings.json](https://github.com/user-attachments/files/17929561/metadata-mappings.json)


4. Create a Sync rule
> In the EIDSR Instance, go to Metadata Sync app
> Go to Events Sync --> Sync Rules 
> Add new sync rule
> Fill in the steps of sync rule to sync EBS and IBS tracker programs. Refer to following sync rule in dev : https://dev.eidsr.znphi.co.zm/api/apps/MetaData-Synchronization/index.html#/sync-rules/events/edit/x3N2xyDt804


5. Setup metadata sync Scheduler
> Download metadata-synchronization-server.zip from https://cloud.eyeseetea.com/index.php/s/X8i4mL2N4PtftiW

> Unzip metadata-synchronization-server.zip

> cd metadata-synchronization-server

> Copy app-config.json from https://cloud.eyeseetea.com/index.php/s/bHzWwjrPTHSm7cM to metadata-synchronization-server folder. Make appropriate changes to app-config.json for UAT/Prod Url and credentials.

> node index.js -c app-config.json

> We need to ensure that the Scheduler auto-starts and is always running on the server. In order to achieve this, at EyeSeeTea we use the Supervisor app instances which run the Scheduler. If you already use this or some other app to achieve something similar, please add Scheduler to the list. If you need further assistance on configuring the Supervisor app, please let us know.


# 2. Mapping Scheduler script setup
Zebra uses an independent script to map Zebra Events Trackers to Alerts. This script is also responsible to send notifications to Zebra users on creation of Zebra alerts. Run the following steps to setup the script on Zebra UAT/Prod instance.

> git clone git@github.com:EyeSeeTea/zebra-dev.git

> cd zebra-dev

> yarn install

> copy .env file attached to zebra-dev folder

> yarn script-map-outbreak-to-alerts 




# 3. Maps
> Custom maps app
> Legend creation




# 4. DHIS Configurations
> Install Zebra App

> Setup continuous analytics every 5 mins

> Setup default starting page as Zebra app.



# 5. Testing

