# Technical Design - Clean Architecture
The ZEBRA code follows the clean architecture design principles. 
<img width="693" alt="Screenshot 2025-01-13 at 7 18 41 PM" src="https://github.com/user-attachments/assets/5259e4bc-5014-42d8-aaac-46e60b60878f" />

<img width="1728" alt="Zebra-CleanArch-Classes" src="https://github.com/user-attachments/assets/2fefb30b-e66b-4540-9267-117cad0016a7" />


Based on clean architecture principles, there are 3 main layers in the code 
## Domain Layer
The Domain layer encapsulates enterprise business rules and can be reused in different applications or different technological parts within a project. They do not change due to external changes

### Entities
Each entity in the  **src/domain/entities** folder corresponds to class/type that represents a business entity in the ZEBRA app. 
For example : `RiskAssessment` class at `src/domain/entities/risk-assessment/RiskAssessment.ts` corresponds to Risk Assessments in the Zebra app. It contains all the data of Event Tracker  Risk Assessments in ZEBRA. 

### Use-cases
Each use case in the **src/domain/usecases** folder implements a business rule in the ZEBRA app. 
For example : `CompleteEventTrackerUseCase` class at `[src/domain/usecases/CompleteEventTrackerUseCase.ts](https://github.com/EyeSeeTea/zebra-dev/blob/development/src/domain/usecases/CompleteEventTrackerUseCase.ts)` is responsible for implementing ALL the business logic of completing a event tracker. 


## Data Layer
The data layer contains all the interactions with external APIs in the code. In our case, all the calls are to DHIS APIs. 

### Repositories
Each **Repository** class in the **src/data/repositories** folder is responsible for CRUD operations of the associated domain entity. 
For example : `RiskAssessmentD2Repository` class at `src/data/repositories/RiskAssessmentD2Repository.ts` is responsible for all CRUD operations related to Risk Assessments in ZEBRA. 

### Constants
Each Constants file in **src/data/repositories/consts** folder has the declarations for ids and codes of DHIS data elements, programs, option sets etc. The also contain mapper functions to map DHIS metadata to domain entities. 
For example : `src/data/repositories/consts/DiseaseOutbreakConstants.ts` contains all the constants associated with an Event Tracker entity in Zebra app which corresponds to the Tracked Entity Type [Zebra](https://metadata.eyeseetea.com/rsl-zebra240/dhis-web-maintenance/index.html#/edit/programSection/trackedEntityType/lIzNjLOUAKA) in [RTSL_ZEBRA](https://metadata.eyeseetea.com/rsl-zebra240/dhis-web-maintenance/index.html#/edit/programSection/program/qkOTdxkte8V) Tracker Program.

### Utils
**src/data/repositories/utils** folder contains utility functions used in the data layer.

## Presentation Layer
This layer is the UI Layer in **src/webapp** folder, it contains the React components, pages, hooks and contexts. 
The components available in the project are : 

### Selector, Text Area, Cards, Search Bar 
![342753885-f4f2ffd9-b087-4ae4-8149-5612525d192c](https://github.com/user-attachments/assets/463adf07-f676-4ec5-8f1a-7d9af89e6a44)
### Buttons, Input Fields
![342753882-4bcd4301-d40d-4eac-84cf-f8a6fbacd575](https://github.com/user-attachments/assets/f150bae3-b588-4b4c-b06e-6cae367a7cae)
### Forms
![342754716-b2bfa6cd-a9c9-420f-bc14-613382ae04dc](https://github.com/user-attachments/assets/4fb4367e-e2ec-42e9-8aeb-8eb40fbdfa49)
### Side Menu
![342754167-fe467745-6a42-4ed7-bb9b-94aeded857f3](https://github.com/user-attachments/assets/df40c2e9-05a5-46ab-9542-0f6bd260d850)

# Data Synchronisation between EIDSR and ZEBRA
EIDSR has the data for EBS and IBS programs at Health Facility, District and Province levels. This data needs to be synced to the Zebra Alerts program periodically. We use the **Metadata Sync App ** to sync this data.

## Data Mapping
1. The **16 Event Management Surveillance (EMS-EBS) (JRuLW57woOB)** Tracker Program is mapped to **RTSL_ZEBRA_ALERTS(MQtbs8UkBxy)**
> * The **Weekly/Daily Update(mRDg7F9tAZH)** Program Stage is mapped to **Daily/Weekly Updates(BTmMxEEl1Xs)** Program Stage

2. The **00 Alert Notification -Tracker (xDsAFnQMmeU)** Tracker Program is mapped to **RTSL_ZEBRA_ALERTS(MQtbs8UkBxy)**
> * The **Weekly/Daily Update(IVsPtKIxhxH)** Program Stage is mapped to **Daily/Weekly Updates(BTmMxEEl1Xs)** Program Stage

The following diagram shows the various components and steps involved in data sync.
<img width="1233" alt="Screenshot 2025-01-14 at 11 37 13 AM" src="https://github.com/user-attachments/assets/3445c548-9679-42ae-8e5c-b75b3878038f" />

# Maps
We use a Zebra custom DHIS2 Maps App to render maps within ZEBRA. 
The source code for the custom maps app : https://github.com/EyeSeeTea/maps-app , branch : [version-1.23.16-zebra](https://github.com/EyeSeeTea/maps-app/tree/version-1.23.16-zebra)

## Compiling the custom app.
In https://github.com/EyeSeeTea/maps-app/tree/version-1.23.16-zebra

* Add in package.json in build script the corresponding DHIS2_BASE_URL and save
* run yarn install
* run yarn build
* You will get the zebra-custom-maps-app.zip to install in the instance
* Remove old version in the instance and install zebra-custom-maps-app.zip (sometimes after this, you have to empty cache and hard reload in browser)


## Map in Dashboard page - All public health events
* Source of map data: the number of active events (TEIs) in the Zebra Alerts program but only the ones that are linked to a National event. Then this number of events would be displayed per province(like in prototype) and if the user drills down in a map then per district. To know TEIs in Zebra Alerts program is linked to a TEI in National Zebra program we need to map
* Source IBS: check disease
* Source EBS: check hazard type (event type)
* When we filter in the Map in Dashboard page by a province, just show that part of the map with the number of active events (TEIs) in the Alerts program  in that province/district, and the rest in white/gray color
* There will be a filter in the top of the page to filter by repond/alert/watch, another by disease, another by hazard type, another by province and another by date (based on enrollment date)
* When choosing filter by province/district → source of map will be the number of active TEIs in Zebra Alerts program created in that org unit (province/district)
* When you click on a province/district in map, you’ll have more info related to the # of events in that specific province/district (map popup): by incident status and inside this by disease the # of TEIs
*  you can drill down/up in map to check districts

### [Metadata](https://docs.google.com/spreadsheets/d/11dSefsH2-yquVfl-zZmEXasIzbZ9siu8X_Fsko020OE/edit?usp=sharing):

program indicator counting number of active TEIs in Zebra Alerts Program:

-IBS (disease, Outbreak ID):
* 1 program indicator counting number of active TEIs in Zebra Alerts Program per disease and each disease per incident status (repond/alert/watch): total = # diseases * 3
* 1 program indicator counting number of active TEIs in Zebra Alerts Program per disease and also matching these 3 incident status: repond/alert/watch (to be able to show map without filtering by any incident status). total = # diseases

-EBS (Event type, EMS Id):
* 1 program indicator counting number of active TEIs in Zebra Alerts Program per hazard type and each hazard type(event type) per incident status (repond/alert/watch): total = # hazard types * 3
* 1 program indicator counting number of active TEIs in Zebra Alerts Program per hazard type and each hazard type(event type) nd also matching these 3 incident status: repond/alert/watch (to be able to show map without filtering by any incident status): total = # hazard types

map-config:
* in datastore: zebra -> maps-config -> dashboard key in the object
* `currentPage`: `DASHBOARD`. Used in maps-app code to show the type of popup in the map
* `mapId`: the id of the map created inside the instance in the not custom Maps app that has all data without filtering
* `programId`: the id of the program (Alerts program ID)
* `programName`: the code of the program (Code of Alerts program)
* `startDate`: the default start date to filter
* `timeField`: The time field to base event aggregation on, in this case `ENROLLMENT_DATE`

## Map in Event tracker page - Districts affected 
* Source of map data: number of suspected cases in Zebra Alerts program or Zebra Case program (depending on the Cases Data Source: eIDSR Case Surveillance or User defined) but taking into account that the TEIs used to calculate the total number of suspected cases should have the same disease that the TEI in Zebra National program shown in the current page if IBS source, or the same hazard type (event type) that the TEI in Zebra National program shown in the current page if EBS source.
* Could be filtered by date (based on EVENT_DATE)
* The popup shows the number of cases of that disease or hazard type (event type) in Zebra Alerts program or Zebra Case program (depending on the Cases Data Source: eIDSR Case Surveillance or User defined) 
*  you can drill down/up in map to check districts

map-config:
* in datastore: zebra -> maps-config -> event_tracker_alerts key in the object or event_tracker_cases key, depending on the Cases Data Source (eIDSR Case Surveillance or User defined)
* `currentPage`: `EVENT_TRACKER`. Used in maps-app code to show the type of popup in the map
* `mapId`: the id of the map created inside the instance in the not custom Maps app that has all data without filtering
* `programId`: the id of the program (Alerts program ID or Case program ID)
* `programName`: the code of the program (Code of Alerts program or Case program)
* `startDate`: the default start date to filter
* `timeField`: The time field to base event aggregation on, in this case EVENT_DATE


### [Metadata](https://docs.google.com/spreadsheets/d/11dSefsH2-yquVfl-zZmEXasIzbZ9siu8X_Fsko020OE/edit?usp=sharing):

* program indicator sum of number of suspected cases in Zebra Alerts Program events and the same for Case program events:
* 1 program indicator sum of number of suspected cases per disease: total = # diseases
* 1 program indicator sum of number of suspected cases per hazard type(event type): total = # hazard types


# Cards and Performance Metrics
The data for cards and performance metrics in the app are implemented as Indicators in DHIS. 
Each card and Performance metric has a corresponding indicator and this data is fetched based on the filters applied and displayed within the app.
The details of this indicator mapping can be found in this document : https://docs.google.com/spreadsheets/d/11dSefsH2-yquVfl-zZmEXasIzbZ9siu8X_Fsko020OE/edit?usp=sharing

# App Configurations in Datastore
There are various App Configurations that are stored in the datastore so that the app can be configured dynamically.
## Individual Disease/Hazard Type 
Each disease/hazard type key contains the alerts, cases, national event tracker id and last sync time details.
## 717-performance-program-indicators
This key contains the indicator details for 717 cards in both dashboard and event tracker.
## active-verified-alerts-program-indicators
This key contains the indicator details for the number of alerts cards in the dashboard filtered by status.
## app-config
Contains app user group details for permissions and case file template details
## resources
Contains resource hierarchy details
## maps-config
Contains the map details for maps in Dashboard and Event tracker pages
## charts-config
Contains the chart details for chart in Event tracker page for each Disease/Hazard Type
###  performance-overview-dimensions
Contains details for indicators for performance overview table details

# Creating forms in Zebra App
The Zebra App have a framework to autogenerate program stages/tracked entity type as a form. The form types can be found at [Configurable Form](https://github.com/EyeSeeTea/zebra-dev/blob/development/src/domain/entities/ConfigurableForm.ts)
Currently the following forms are supported :
* disease-outbreak-event
* disease-outbreak-event-case-data
* risk-assessment-grading
* risk-assessment-summary
* risk-assessment-questionnaire
* incident-action-plan
* incident-response-actions
* incident-response-action
* incident-management-team-member-assignment

## useForm
The [https://github.com/EyeSeeTea/zebra-dev/blob/development/src/webapp/pages/form-page/useForm.ts](useForm) custom hook is responsible for loading a generated form given a form type and entity id. It is also responsible for saving the form data to the appropriate DHIS stage.
It also handles adding and removing new options in risk assessment questionnaire form and incident response actions form.
Some important code references: 
* GetConfigurableFormUseCase - fetches and returns the empty/populated form based on form type.
* SaveEntityUseCase - saves the populated form to appropriate DHIS program stage/TEA
* mapEntityToFormState - generates the form based on definition
* mapFormStateToEntityData - generates the entity from the populated form
* updateAndValidateFormState - updates and validates the form based on form type

