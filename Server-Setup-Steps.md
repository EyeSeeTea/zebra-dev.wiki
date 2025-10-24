From an app point of view, the following steps need to be run on server instance. 


Note : These steps should be done after the DHIS and metadata setup is done.

# 1. Setup metadata sync 
Zebra uses Metadata Sync App to sync events between EIDSR instance and Zebra instance. Install latest metadata sync app in EIDSR instance. You can find latest realese here: https://github.com/EyeSeeTea/metadata-synchronization-blessed/releases

The EBS and IBS tracker programs in EIDSR instance is mapped to Zebra Alerts in Zebra instance. 

1. Instance white listing 
> In the EIDSR Instance, go to system settings app
> Go to "Access" menu on left nav bar
> Add "https://zebra.znphi.co.zm" to the CORS whitelist

<img width="1038" height="862" alt="image" src="https://github.com/user-attachments/assets/5416acc5-329a-412c-be8a-d63b5d5b5429" />

***

2. Add instance settings
> In the EIDSR Instance, go to Metadata Sync app
> Go to "Instance Settings" 
> Add new instance
> Add Zebra instance settings, and click on TEST CONNECTION to know if you are properly connected to the instance. The following is the example for dev instance setup. Change the URL and credentials to UAT/Prod accordingly.
The current Zebra PROD instance is: https://zebra.znphi.co.zm

<img width="1042" height="623" alt="image" src="https://github.com/user-attachments/assets/f9ccedee-be5c-490d-9c95-127e19aaddb0" />

***

3. Add instance settings
> In the EIDSR Instance, go to Metadata Sync app

> Go to "Instance Settings" 

> Select Zebra Instance and click on "Metadata Mapping"

> You can manually map each program, program stage, Tracked Entity Attribute, Options in Option sets and Org Units.

For that you can click on:

<img width="256" height="131" alt="image" src="https://github.com/user-attachments/assets/3157f45c-f7d8-4e0b-b9df-050e4356b31e" />

and select from the list the metadata item from zebra to map.

To map the Options go to Global and select Options in the dropdown and select following Option sets in the dropdown to map their options to ZEBRA instance options:
* PHEOC Status
* Signal / Event Types
* Verification Status
* Agents/Syndrome names
* IBS Alert Conditions 

To map the Organisation Units go to Organisation unit mapping and map every org unit to its corresponding org unit in Zebra.

Now go to Program (events) mapping and select Tracker Program with Program Stages in the dropdown:
* Map 00 Alert Notification -Tracker to RTSL_ZEBRA_ALERTS only Daily/Weekly Update
* Map 16 Event Management Surveillance (EMS-EBS) to RTSL_ZEBRA_ALERTS only Weekly/Daily Update

Lastly, select in the dropdown Tracker Entity Attribute (to TEI) and map the Tracked Entity Attributes:
* Alert ID to Outbreak ID
* Date Reported National to Date Notified
* Detection date (District) to DAte detected
* Disease/Condition/Event Notified to Alerts suspected Disease
* IBS Disease/Condition/Event Notified to Alerts suspected Disease
* EMS ID to EMS ID
* Event Intervention by date to Date Responded
* Event start date to DAte Emerged
* IBS Date of detection to Date Detected
* IBS Date of emergence to Date Emerged
* IBS Date of intervention to Date Responded
* IBS Date of notification to Date Notified
* IBS National PHEOC Status to National Incident Status
* IBS Verification Status to Verification Status
* IBS Verified By to Alert Incident Manager Name
* Signal/Event created by to Alert Incident Manager Name
* Signal/Event verification status to Verification Status
* Signal/event type to Event type
* Date Reported National to Date Detected
* Detection date (District) to Date Detected
* Event Intervention by date to Date Responded
* Event start date to Date Emerged
* Agent/syndrome to Alert Suspected Disease (but only the Agent/Syndromes in ZEBRA, the rest to Unknown)
* IBS Disease/Condition/Event Notified to Alert Suspected Disease (but only the Diseases in ZEBRA, the rest to Unknown)

For example 00 Alert Notification -Tracker mapped to RTSL_ZEBRA_ALERTS only Daily/Weekly Update Program Stage:

<img width="1617" height="637" alt="image" src="https://github.com/user-attachments/assets/4eaefa49-d636-4aa5-915a-e79b9957ac97" />

***

4. Create a Sync rule
> In the EIDSR Instance, go to Metadata Sync app
> Go to Events Sync --> Sync Rules 
> Add new sync rule
> Fill in the steps of sync rule to sync EBS and IBS tracker programs.

* In organisation units step choose all the districts (or choose all the organizations units where the alerts you want to sync are).
* In programs filter by Tracker Program with Program Stages and choose only 00 Alert Notification - Tracker and 16Event Management Surveillance (EMS-EBS) (or choose all programs where the alerts you want to sync are). 

<img width="869" height="804" alt="image" src="https://github.com/user-attachments/assets/caad833d-2bea-49e2-8e96-399d1e9a55ea" />


* In Period choose Since last successful execution. And the other dropdowns choose Last updated date.

<img width="727" height="612" alt="image" src="https://github.com/user-attachments/assets/8e1ca7f5-152c-49de-b393-74c3b99b7125" />

* Choose all TEIs, disable Sync all events and do not choose any as we only need to sync the attributes of each TEI. 
* And in Scheduling enable it and set Frequency `0 0 */2 * * ?` (At 0 minutes past the hour, every 2 hours)

<img width="727" height="612" alt="image" src="https://github.com/user-attachments/assets/82d9c854-ad46-42e8-b7d7-9a9c17d00980" />

***

5. Replicating Metadata Sync Setup in New Environment

The new environment should have the same metadata as the original environment.

1- The first step is to install the app in the new environment and add the destination instance.

2- Next is the mapping. Mapping takes a long time, but if you already have an environment with the mapping configured, you can copy the mapping from the data store.

* Go to the environment you want to replicate and go to datastore > to metadata-synchronization namespace  > instances key. Check the instance ID of the destination instance.
* Go to datastore > to metadata-synchronization namespace  > mappings key. Search for the instance ID to know the ID of the mapping. With this ID search for mappings-<MAPPING_ID> key.
* Now in the new environment, go to datastore > to metadata-synchronization namespace  > instances key. Here you can check the ID of the destination instance created in the first step.
* Create the mappings key in this new environment with this structure and change the ID of the owner to the ID of the instance created in the first step and save it.

<img width="250" height="159" alt="image" src="https://github.com/user-attachments/assets/47bf2a1c-0ad6-489d-943b-8f20578c5e55" />

*  Create the mappings-<MAPPING_ID> key and copy the mappings-<MAPPING_ID> key from the environment you want to replicate to the mappings-<MAPPING_ID> key in this new environment and save it.
* You can check in mappings in the app that everything is correct.

3- For sync rules you can also copy the configuration of the environment you want to replicate into the new environment in data store

* Go to the environment you want to replicate and go to datastore > to metadata-synchronization namespace  > rules key. Search for the rule you want to copy to know the ID of the rule (you can check it by name). Also search for the rules-<RULE_ID>
* Now in the new environment, go to datastore > to metadata-synchronization namespace  > rules key. Copy and add the rule from the other environment and change the targetInstances to add the ID of the destination instance created in the first step.
* Create the rules-<RULE_ID> key and copy the rules-<RULE_ID> key from the environment you want to replicate to the rules-<RULE_ID> key in this new environment and save it.
* Check in the app that everything is correct.

***

6. Troubleshooting

Q1:  The synchronization rule is failing

Answer: Please check that the user has the correct permissions or if the connection of the instance is ok. Also, check that the data to be synchronised is correct and not corrupted in the source instance. To get more information about the error you can run the sync rule with the inspector open in the network tab

Q2:  How can I change the scheduling time?

Answer: Go to Events Sync > Sync Rules, go to the corresponding rule and in the step 9 you can change the cron expression

Q3:  How can I disable the scheduling?

Answer: Go to Events Sync > Sync Rules, click on the three dots of the corresponding rule and toggle scheduling.

Q4:  How can I check the last executed time?

Answer: Go to Events Sync > Sync Rules

Q5: Why does it fail to click ‘TEST CONNECTION’ when I add a new instance?

Answer: Check if the instance is in the CORS whitelist of eIDSR. Check if the URL and the username and password are correct.

***

7. Setup metadata sync Scheduler
> Download metadata-synchronization-server.zip: https://github.com/EyeSeeTea/metadata-synchronization-blessed/releases

> Unzip metadata-synchronization-server.zip

> cd metadata-synchronization-server

> Copy app-config.json from [ADD SECURE LINK TO SHARE] to metadata-synchronization-server folder. Make appropriate changes to app-config.json for UAT/Prod Url (baseUrl) and credentials (username and password).

> It can be executed with: `node index.js -c app-config.json`

> If you already have an scheduler configured in the server:

Find where the metadata-synchronization-server is currently located (should be inside a "metadata-synchronization-server" directory)

Create a backup of the whole folder `tar -czf mdsync-server.prev.tar.gz metadata-synchronization-server`

At the same level as where the metadata-synchronization-server folder is (not inside the folder itself), unzip the new version of the app `unzip metadata-synchronization-server.zip`. It will ask to overwrite the contents (do it)

Locate the current mdsync process and kill it `ps -ef | awk '/[n]ode index.js -c app-config.json/ {system("kill "$2)}' `

Wait a few seconds for supervisor to run it again. Confirm that is running with `ps -ef | grep '[n]ode index.js -c app-config.json' ` 

### Node Version Manager (nvm): Installing and Managing Node.js Versions

The metadata sync Scheduler requires a compatible version of Node.js to run correctly. It has been verified to work with version `v16.14.0`. If your system uses an incompatible or older version, we recommend using **nvm (Node Version Manager)** to install and manage multiple Node.js versions easily and safely.

#### Installing `nvm`

Run the following command to install `nvm`:

```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

After installation, load `nvm` in your current shell session:

```bash
source ~/.bashrc
```

Verify the installation:

```bash
nvm --version
```

#### Installing a Specific Node.js Version

To install the version required for the Scheduler:

```bash
nvm install 16.14.0
```


#### Using Node.js from `nvm` with Supervisor

Since `nvm` does not install Node.js globally, the `node` binary may not be found by services like **Supervisor**. To ensure Supervisor uses the correct version of Node.js, you must reference the **absolute path** to the Node.js binary installed via `nvm`.

To find the full path, run:

```bash
nvm which 16.14.0
```

For example, it might return:

```
/home/your-user/.nvm/versions/node/v16.14.0/bin/node
```

Then update your Supervisor configuration (`/etc/supervisor/conf.d/mdsync.conf`) to use this path:

```ini
[program:mdsync-server]
directory=/path/to/metadata-synchronization-server
command=/home/your-user/.nvm/versions/node/v16.14.0/bin/node index.js -c app-config.json
autostart=true
autorestart=true
stdout_logfile=/path/to/metadata-synchronization-server/dev-stdout.log
stderr_logfile=/path/to/metadata-synchronization-server/dev-stderr.log
```

Save the file and reload Supervisor:

```bash
sudo supervisorctl reload
sudo supervisorctl status
```


> We need to ensure that the Scheduler auto-starts and is always running on the server. In order to achieve this, at EyeSeeTea we use the Supervisor app instances which run the Scheduler. If you already use this or some other app to achieve something similar, please add Scheduler to the list. If you need further assistance on configuring the Supervisor app, please let us know.

> Supervisor App:

> `sudo apt-get install supervisor`

> `sudo supervisorctl status`

> `sudo nano /etc/supervisor/conf.d/mdsync.conf`

```
[program:mdsync-server]
directory=ADD HERE THE ROUTE WHERE metadata-synchronization-server FOLDER IS WITH index.js and the app-config.json
command=node index.js -c app-config.json
autostart=true
autorestart=true
stdout_capture_maxbytes=50MB
stderr_capture_maxbytes=50MB
stdout_logfile=ADD HERE THE ROUTE WHERE metadata-synchronization-server FOLDER IS WITH index.js and the app-config.json and add this at the end `/dev-stdout.log`
stderr_logfile=ADD HERE THE ROUTE WHERE metadata-synchronization-server FOLDER IS WITH index.js and the app-config.json and add this at the end `/dev-stderr.log`
```

> `sudo supervisorctl reload`

> `sudo supervisorctl status`

> `sudo systemctl enable supervisor` → for enable it as service


> Check if works supervisor App:

> `ps aux | grep index.js`

> `sudo kill -s 9 PID`

> `sudo supervisorctl status` → and check uptime

> Stop supervisor App

> `sudo supervisorctl stop all`

> `sudo supervisorctl status`

> `sudo systemctl disable supervisor` → for disable it as service

Some commands of Supervisor App:

> Enable Supervisor to start automatically on system boot

> `sudo systemctl enable supervisor`

> Start the Supervisor service immediately (without rebooting)

> `sudo systemctl start supervisor`

> Check the current status of the Supervisor service

> `sudo systemctl status supervisor`

> Check the status of all processes managed by Supervisor

> `sudo supervisorctl status`

> Reload Supervisor configuration (reloads .conf files)

> `sudo supervisorctl reload`

> Restart the Supervisor daemon and all managed processes

> `sudo systemctl restart supervisor`

> Stop the Supervisor service

> `sudo systemctl stop supervisor`

> Disable Supervisor from starting at boot

> `sudo systemctl disable supervisor`

> View logs for Supervisor service (via journalctl)

> `sudo journalctl -u supervisor`

Troubleshooting:
> To avoid certificate issues we need use `NODE_TLS_REJECT_UNAUTHORIZED=0` in the metadata scheduler script.

# 2. Mapping Scheduler script setup
Zebra uses an independent script to map Zebra Events Trackers to Alerts. This script is also responsible to send notifications to Zebra users on creation of Zebra alerts. Run the following steps to setup the script on Zebra UAT/Prod instance.

> `git clone git@github.com:EyeSeeTea/zebra-dev.git`

> `cd zebra-dev`

> `git pull origin development`

> `nvm use`

nvm use will fail if the correct version is not installed. You need to install it as shown in the Troubleshooting explanation and locate its absolute path if you want to use it in a script that does not load the environment variables.

> `yarn install`

To use Yarn, we recommend installing it using NVM by running: `npm install -g yarn`

> copy .env file with zebra credentials to zebra-dev folder (change VITE_DHIS2_BASE_URL and VITE_DHIS2_AUTH with correct credentials)
This is only one example of the .env content:

[env-data.json](https://github.com/user-attachments/files/20552019/env-data.json)

> To run the script once: `yarn script-map-outbreak-to-alerts` 

> Once the script works, this needs to be run every X hours on the server by setting up a cron job. This example is every 2 hours but starting 15 minutes past the hour:

15 */2 * * * echo "[$(date)] Running mapping script" >> ROUTE TO zebra-dev FOLDER and add at the end `/cron.log` && cd ROUTE TO zebra-dev FOLDER && yarn script-map-outbreak-to-alerts >> ROUTE TO zebra-dev FOLDER and add at the end `cron.log` 2>&1

Example:
> `15 */2 * * * echo "[$(date)] Running outbreak script" >> /home/user/zebra-dev/cron.log && cd /home/user/zebra-dev && yarn script-map-outbreak-to-alerts >> /home/user/zebra-dev/cron.log 2>&1`


> You also can check the logs in ZEBRA_MAPPING_LOGGER program at National Org Unit level, or in the cron.log file.

Troubleshooting:
### Node Version Manager (nvm): Installing and Managing Node.js Versions

The Mapping script in ZEBRA requires a compatible version of Node.js to run correctly. It has been verified to work with version `v18.19.0`. If your system uses an incompatible or older version, we recommend using **nvm (Node Version Manager)** to install and manage multiple Node.js versions easily and safely.

#### Installing `nvm`

Run the following command to install `nvm`:

```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

After installation, load `nvm` in your current shell session:

```bash
source ~/.bashrc
```

Verify the installation:

```bash
nvm --version
```

#### Installing a Specific Node.js Version

To install the version required for the Scheduler:

```bash
nvm install 18.19.0
```

#### Using Node.js from `nvm`

Since `nvm` does not install Node.js globally, the `node` binary may not be found by some services. To ensure the service uses the correct version of Node.js, you must reference the **absolute path** to the Node.js binary installed via `nvm`.

To find the full path, run:

```bash
nvm which 18.19.0
```

For example, it might return:

```
/home/your-user/.nvm/versions/node/v18.19.0/bin/node
```

> This tells your shell where nvm is installed: `export NVM_DIR="$HOME/.nvm"` 
> Load the nvm script if it exists: `[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"`
> Script:
```
#!/bin/bash
export NVM_DIR="/root/.nvm"
source "$NVM_DIR/nvm.sh"
nvm use 18.19.0 > /dev/null
echo "[$(date)] Running mapping script" >> /home/znphi/zebra-dev/outbreak.log
cd /home/znphi/zebra-dev/
/root/.nvm/versions/node/v18.19.0/bin/yarn script-map-outbreak-to-alerts >> /home/znphi/zebra-dev/outbreak.log 2>&1
```

# 3. Maps

1. Make sure that the org units have the geometry imported as well

2. Import or create if not available the legend needed for Dashboard and Event Tracker page maps
> RTSL_ZEB_LEG_DASHBOARD_ACTIVE_VERIFIED

> RTSL_ZEB_LEG_EVENT_TRACKER_CASES

3. Import maps or create if not available in core Maps app (not custom) the maps needed:
> Event tracker Alerts: # of Cases (RTSL_ZEBRA_CASE program)
![image](https://github.com/user-attachments/assets/e7fa2929-acfe-4a6c-bd4a-9be84ec83736)
![image](https://github.com/user-attachments/assets/4e21f555-4fa5-475e-8ef2-f29600b39c20)
![image](https://github.com/user-attachments/assets/debd164e-e1bd-4780-8dab-36ba51d88e22)

> Dashboard: # of active verified (RTSL_ZEBRA_ALERTS program)

![image](https://github.com/user-attachments/assets/840b3d83-e1b1-45ea-a596-098a1b0986b8)
![image](https://github.com/user-attachments/assets/aba6f882-dac9-4376-8187-c203284cc5dc)
![image](https://github.com/user-attachments/assets/a31dd597-b98c-4e61-a306-e5910e6c13e9)


4. Make sure in datastore we have inside zebra:
* key `maps-config`: where we need the corresponding `mapId` for each map page, the `programId` and `programName`, the `startDate` if there is no duration filter applied (it will go from this start date to current date), and the `timeFiled` which is used to know which field to target when filtering by duration.

For checking the mapId go to core Maps app --> File --> Open --> Choose Dashboard or Event tracker map --> check in the URL the Id. `programId` will be the id of program RTSL_ZEBRA_ALERTS and `programName` has to be directly RTSL_ZEBRA_ALERTS (or the corresponding code of RTSL_ZEBRA_ALERTS in the instance)

```
{
  "dashboard": {
    "currentPage": "DASHBOARD",
    "mapId": "o21gyy5skXI",
    "programId": "MQtbs8UkBxy",
    "programIndicatorDatastoreKey": "active-verified-alerts-program-indicators",
    "programName": "RTSL_ZEBRA_ALERTS",
    "startDate": "2000-01-01",
    "timeField": "ENROLLMENT_DATE"
  },
  "event_tracker": {
    "currentPage": "EVENT_TRACKER",
    "mapId": "ekmIpnv7d1t",
    "programId": "A0fHWmkFPzX",
    "programIndicatorDatastoreKey": "suspected-cases-cases-program-indicators",
    "programName": "RTSL_ZEBRA_CASE",
    "startDate": "2000-01-01",
    "timeField": "EVENT_DATE"
  }
}
```

* key `active-verified-alerts-program-indicators`: indicators used in Dashboard map (RTSL_ZEBRA_ALERTS program). `disease`, `incidentStatus` should be the values selected in the filters of the page or `ALL` if apply to all and `null` if it does not apply, `id` is the id of the program indicator and name could appear in the map popup.

Here you can find an example without the `id` that you can check in datastore of dev instance or in the excel of program indicators: 
[example-active-verified-alerts-program-indicators.json](https://github.com/user-attachments/files/20584820/example-active-verified-alerts-program-indicators.json)


```
[
  {
    "disease": "ALL",
    "id": "",
    "incidentStatus": "ALL",
    "name": "Number of active verified"
  },
  {
    "disease": "ALL",
    "id": "",
    "incidentStatus": "Watch",
    "name": "Number of active verified - Watch"
  },
...
]
```

* key `suspected-cases-cases-program-indicators`: program indicators used in Event tracker map (RTSL_ZEBRA_CASE program). `disease`, `incidentStatus` and should be the code in the option set or `ALL` if apply to all and `null` if it does not apply, `id` is the id of the program indicator and name could appear in the map popup. `dataSource` is ND1 or ND2, or null if not apply

Here you can find an example without the `id` that you can check in datastore of dev instance or in the excel of program indicators: 
[example-suspected-cases-cases-program-indicators.json](https://github.com/user-attachments/files/20668257/example-suspected-cases-cases-program-indicators.json)


```
[
  {
    "disease": "ALL",
    "id": "",
    "incidentStatus": "ALL",
    "name": "Number of Cases",
    "dataSource": null,
  },
  {
    "disease": "RTSL_ZEB_OS_DISEASE_ACUTE_RESPIRATORY",
    "id": "",
    "incidentStatus": null,
    "name": "Number of Cases - Acute respiratory",
    "dataSource": null,
  }
...
]
```

5. Now for Custom Maps app: 

> The repository is https://github.com/EyeSeeTea/maps-app 

:warning: The Custom Maps App (core app) of Zebra instance has version 1.23.16, hence in the repo there is a branch version-1.23.16 to work with this version. From this version branch there is a branch called [version-1.23.16-zebra](https://github.com/EyeSeeTea/maps-app/tree/version-1.23.16-zebra) that is the one used in ZEBRA project to build Zebra custom DHIS2 Maps App, so this branch never has to be removed or merged

> Make sure to merge all PRs to have all the features you need for maps-app into `version-1.23.16-zebra` branch

> Build in this branch the app:

1. Add in package.json in build script the corresponding `DHIS2_BASE_URL` and save
2. run `yarn install`
3. run `yarn build`
4. You will get the `zebra-custom-maps-app.zip` 

> **Remove old verion in the instance and install `zebra-custom-maps-app.zip` (sometimes after this, you have to empty cache and hard reload in browser)**

Troubleshooting:
> Test in ZEBRA App if everything is well installed. If not check if you have all changes in `version-1.23.16-zebra` branch and if the `DHIS2_BASE_URL` is the correct one. Also check all datastore configurations are ok.

# 4. DHIS Configurations
> Install Zebra App

> Setup continuous analytics every 5 mins

> Setup default starting page as Zebra app.

> Charts and Cards setup - ensure that all keys present in Zebra dev instance datastore, are migrated to prod instance.


# 5. Testing

