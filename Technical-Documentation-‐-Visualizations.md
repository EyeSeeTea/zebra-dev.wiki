# Charts
We display DHIS visualisations within an iframe for charts in the Zebra App.


## Cases, Deaths and Risk Assessment History Chart
* Each disease has a data visualizer visualisation created in DHIS.
eg : dhis-web-data-visualizer/#/LIS98orZpQq is the visualisation for Risk Assessment History for COVID 19. 
* The id of the visualisation is stored in the datastore. 
* The Zebra App reads the id from datastore based on selected disease type and displays the corresponding visualisation.

## charts-config
The charts config datastore key contains the ids of the visualisations grouped by disease. Combined charts for "Cases & Deaths" can have a visualisation id for each datastore (ND1/ND2) if case data source is eIDSR, or total counts if User Defined
eg: The following are the chart configuration for AFP


<img width="394" alt="Screenshot 2025-01-31 at 1 37 51 PM" src="https://github.com/user-attachments/assets/38f7b303-520d-4bcb-bfbc-b03aa4c075cc"/>

[example-charts-config.json](https://github.com/user-attachments/files/20668623/example-charts-config.json)


# Maps
We use a Zebra custom DHIS2 Maps App to render maps within ZEBRA. 
The source code for the custom maps app : https://github.com/EyeSeeTea/maps-app , branch : [version-1.23.16-zebra](https://github.com/EyeSeeTea/maps-app/tree/version-1.23.16-zebra)

The Custom Maps App (core app) of Zebra instance has version 1.23.16, hence in the repo there is a branch version-1.23.16 to work with this version. From this version branch there is a branch called [version-1.23.16-zebra](https://github.com/EyeSeeTea/maps-app/tree/version-1.23.16-zebra) that is the one used in ZEBRA project to build Zebra custom DHIS2 Maps App, so this branch never has to be removed or merged

Compiling and install the maps app:

1. Make sure to merge all PRs to have all the features you need for maps-app into `version-1.23.16-zebra` branch. Go to this branch.
2. Add in package.json in build script the corresponding `DHIS2_BASE_URL` and save
3. run `yarn install`
4. run `yarn build`
5. You will get the `zebra-custom-maps-app.zip` 
6. **Remove old verion in the instance and install `zebra-custom-maps-app.zip` (sometimes after this, you have to empty cache and hard reload in browser)**

Troubleshooting:
Test in ZEBRA App if everything is well installed. If not check if you have all changes in `version-1.23.16-zebra` branch and if the `DHIS2_BASE_URL` is the correct one. Also check all datastore configurations are ok.

## Map in Dashboard page - All public health events
* Source of map data: the number of active and verified events (TEIs) in the Zebra Alerts program. Then this number of events would be displayed per province and if the user drills down in a map then per district.
* Source IBS: check disease
* When we filter in the Map in Dashboard page by a province, just show that part of the map with the number of active and verified alerts (TEIs) in the Alerts program in that province/district.
* There will be a filter in the top of the page to filter by repond/alert/watch, another by disease, another by province and another by date (based on enrollment date)
* When choosing filter by province/district → source of map will be the number of active and verified alerts (TEIs) in Zebra Alerts program created in that org unit (province/district)
* When you click on a province/district in map, you’ll have more info related to the # of events in that specific province/district (map popup): by incident status and inside this by disease the # of TEIs
*  you can drill down/up in map to check districts

### [Metadata](https://docs.google.com/spreadsheets/d/11dSefsH2-yquVfl-zZmEXasIzbZ9siu8X_Fsko020OE/edit?usp=sharing):

program indicator counting number of active verified alerts (TEIs) in Zebra Alerts Program:

-IBS (disease, Outbreak ID):
* 1 program indicator counting number of active verified alerts (TEIs) in Zebra Alerts Program per disease and each disease per incident status (repond/alert/watch): total = # diseases * 3
* 1 program indicator counting number of active verified alerts (TEIs) in Zebra Alerts Program per disease and also matching these 3 incident status: repond/alert/watch (to be able to show map without filtering by any incident status). total = # diseases

-EBS (Event type, EMS Id):
* 1 program indicator counting number of active verified alerts (TEIs) in Zebra Alerts Program per hazard type and each hazard type(event type) per incident status (repond/alert/watch): total = # hazard types * 3
* 1 program indicator counting number of active verified alerts (TEIs) in Zebra Alerts Program per hazard type and each hazard type(event type) nd also matching these 3 incident status: repond/alert/watch (to be able to show map without filtering by any incident status): total = # hazard types

map-config:
* in datastore: zebra -> maps-config -> dashboard key in the object
* `currentPage`: `DASHBOARD`. Used in maps-app code to show the type of popup in the map
* `mapId`: the id of the map created inside the instance in the not custom Maps app that has all data without filtering
* `programId`: the id of the program (Alerts program ID)
* `programName`: the code of the program (Code of Alerts program)
* `startDate`: the default start date to filter
* `timeField`: The time field to base event aggregation on, in this case `ENROLLMENT_DATE`
* `programIndicatorDatastoreKey`: the key in datastore to get program indicators needed (In Alerts Dashboard: `active-verified-alerts-program-indicators`)

## Map in Event tracker page - Districts affected 
* Source of map data: number of suspected cases in Zebra Case program either broken down by data source (ND1/ND2) or total number (depending on the Cases Data Source: eIDSR Case Surveillance or User defined) but taking into account that the alerts (TEIs) used to calculate the total number of suspected cases should have the same confirmed disease that the disease outbreak event (TEI) in Zebra National program shown in the current page.
* Could be filtered by date (based on EVENT_DATE)
* Could be filtered by data source (if eIDSR)
* The popup shows the number of cases of that disease program by data source or total (depending on the Cases Data Source: eIDSR Case Surveillance or User defined) 
*  you can drill down/up in map to check districts

map-config:
* in datastore: zebra -> maps-config -> event_tracker_cases key
* `currentPage`: `EVENT_TRACKER`. Used in maps-app code to show the type of popup in the map
* `mapId`: the id of the map created inside the instance in the not custom Maps app that has all data without filtering
* `programId`: the id of the program (Alerts program ID or Case program ID)
* `programName`: the code of the program (Code of Alerts program or Case program)
* `startDate`: the default start date to filter
* `timeField`: The time field to base event aggregation on, in this case EVENT_DATE
* `programIndicatorDatastoreKey`: the key in datastore to get program indicators needed (In Event tracker page: `suspected-cases-cases-program-indicators`)


### [Metadata](https://docs.google.com/spreadsheets/d/11dSefsH2-yquVfl-zZmEXasIzbZ9siu8X_Fsko020OE/edit?usp=sharing):

* program indicator sum of number of suspected cases in Zebra Alerts Program events and the same for Case program events:
* 1 program indicator sum of number of suspected cases per disease: total = # diseases


# Cards and Performance Metrics
The data for cards and performance metrics in the app are implemented as Indicators in DHIS. 
Each card and Performance metric has a corresponding indicator and this data is fetched based on the filters applied and displayed within the app.
The details of this indicator mapping can be found in this document : https://docs.google.com/spreadsheets/d/11dSefsH2-yquVfl-zZmEXasIzbZ9siu8X_Fsko020OE/edit?usp=sharing

# App Configurations in Datastore
There are various App Configurations that are stored in the datastore so that the app can be configured dynamically.
## Individual Disease 
Each disease key contains the alerts, cases, national event tracker id and last sync time details.

## alerts-717-performance-program-indicators
This key contains the indicator details for 717 cards in eIDSR Alerts dashboard (RTSL_ZEBRA_ALERTS program)

## completed-alerts-717-performance-program-indicators
This key contains the indicator details for completed events for the 717 cards in eIDSR Alerts dashboard (RTSL_ZEBRA_ALERTS program)

## national-717-performance-program-indicators
This key contains the indicator details for 717 cards in Zebra Events dashboard(RTSL_ZEBRA program)

## event-tracker-717-performance-program-indicators
This key contains the indicator details for 717 cards in Event Tracker page (RTSL_ZEBRA program)

## total-717-performance-program-indicators
This key contains the indicator details for the total number of events for the 717 cards in eIDSR Alerts dashboard (RTSL_ZEBRA_ALERTS program) and Zebra Events dashboard(RTSL_ZEBRA program)  

## active-verified-alerts-program-indicators
This key contains the indicator details for the number of alerts cards and map in the Zebra Events dashboard (RTSL_ZEBRA_ALERTS program)

## app-config
Contains app user group details for permissions, case file template details, default data source (ND1 by default) when creating a national event

## resources
Contains resource hierarchy details

## maps-config
Contains the map details for maps in Dashboard and Event tracker pages

## charts-config
Contains the chart details for chart in Event tracker page for each Disease
##  performance-overview-dimensions
Contains details for indicators for performance overview table details in Zebra Events dashboard (from RTSL_ZEBRA program).

##  cases-program-event-tracker-overview-ids
Contains details for indicators for performance overview table details in Zebra Events dashboard (from RTSL_ZEBRA_CASE program)

##  alerts-program-event-tracker-overview-ids
Contains details for indicators for performance overview table details in eIDSR Alerts dashboard (from RTSL_ZEBRA_ALERTS)

## suspected-cases-alerts-program-indicators
Contains indicators for map in event tracker page (program RTSL_ZEBRA_ALERTS)

## suspected-cases-cases-program-indicators
Contains indicators for map in event tracker page (program RTSL_ZEBRA_CASE)

## alerts-program-event-tracker-overview-ids
Contains indicators for overview cards in event tracker page (program RTSL_ZEBRA_ALERTS)

## cases-program-event-tracker-overview-ids
Contains indicators for overview cards in event tracker page (program RTSL_ZEBRA_CASE)
