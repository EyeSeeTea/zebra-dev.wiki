# Clean Architecture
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
https://private-user-images.githubusercontent.com/49402898/344090254-60acb927-4347-42cd-846f-fffa7582cc73.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzY3ODA1NzIsIm5iZiI6MTczNjc4MDI3MiwicGF0aCI6Ii80OTQwMjg5OC8zNDQwOTAyNTQtNjBhY2I5MjctNDM0Ny00MmNkLTg0NmYtZmZmYTc1ODJjYzczLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAxMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMTEzVDE0NTc1MlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTQ3YjBlZGUwNDAzYjJhYjBmNWJkNDBmNjZhZDUyMTFiYmQ0ODNkYmU3YWZkYjMxYWVlNmRhMDdkY2E0Y2M5MDMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.dI67LvlZIT1Dq4IdT18ZnivyGgcb7B8dSzTpbFY9dbI

