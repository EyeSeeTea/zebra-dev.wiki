# Technical Design - Clean Architecture
The ZEBRA code follows the clean architecture design principles. 
<img width="693" alt="Screenshot 2025-01-13 at 7 18 41 PM" src="https://github.com/user-attachments/assets/5259e4bc-5014-42d8-aaac-46e60b60878f" />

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
> * The **Weekly/Daily Update(mRDg7F9tAZH)** Program Stage is mapped to ** Daily/Weekly Updates(BTmMxEEl1Xs)** Program Stage

2. The **00 Alert Notification -Tracker (xDsAFnQMmeU)** Tracker Program is mapped to **RTSL_ZEBRA_ALERTS(MQtbs8UkBxy)**
> * The **Weekly/Daily Update(IVsPtKIxhxH)** Program Stage is mapped to ** Daily/Weekly Updates(BTmMxEEl1Xs)** Program Stage



