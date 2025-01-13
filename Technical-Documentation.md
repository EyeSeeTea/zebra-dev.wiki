# Clean Architecture
The ZEBRA code follows the clean architecture design principles. 
<img width="693" alt="Screenshot 2025-01-13 at 7 18 41 PM" src="https://github.com/user-attachments/assets/5259e4bc-5014-42d8-aaac-46e60b60878f" />

Based on clean architecture principles, there are 3 main layers in the code 
## Domain Layer
### Entities
Each entity in the  **src/domain/entities** folder corresponds to class/type that represents a business entity in the ZEBRA app. 
For example : `RiskAssessment` class at `src/domain/entities/risk-assessment/RiskAssessment.ts` corresponds to Risk Assessments in the Zebra app. It contains all the data of Event Tracker  Risk Assessments in ZEBRA. 

### Use-cases
Each use case in the **src/domain/usecases** folder implements a business rule in the ZEBRA app. 

## Data Layer
The data layer contains all the interactions with external APIs in the code. In our case, all the calls are to DHIS APIs. 
Each **Repository** class in the **src/data/repositories** folder is responsible for CRUD operations of the associated domain entity. 
