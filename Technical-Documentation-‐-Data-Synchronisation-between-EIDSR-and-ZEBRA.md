
EIDSR has the data for EBS and IBS programs at Health Facility, District and Province levels. This data needs to be synced to the Zebra Alerts program periodically. We use the **Metadata Sync App ** to sync this data.

## Data Mapping
1. The **16 Event Management Surveillance (EMS-EBS) (JRuLW57woOB)** Tracker Program is mapped to **RTSL_ZEBRA_ALERTS(MQtbs8UkBxy)**
> * The **Weekly/Daily Update(mRDg7F9tAZH)** Program Stage is not mapped because we only need the attributes of the TEIs

2. The **00 Alert Notification -Tracker (xDsAFnQMmeU)** Tracker Program is mapped to **RTSL_ZEBRA_ALERTS(MQtbs8UkBxy)**
> * The **Weekly/Daily Update(IVsPtKIxhxH)** Program Stage is not mapped because we only need the attributes of the TEIs

The following diagram shows the various components and steps involved in data sync.

![image](https://github.com/user-attachments/assets/ca611818-946d-48d0-8053-0056af548d98)

STEP 1 - Sync District Level Alerts (EBS and IBS) as TEIs (only Attributes) using Metadata Sync

STEP 2 - Map new District Level Alert TEIs with existing National Level TEI (if any) based on Disease and if the Alert is Active and verified and has PHEOC status Respond. Set Confirmed Diseases of District Level Alert TEIs as the Suspected Disease and Unknown if not found in Zebra Diseases.

STEP 3 - Send Notification on creation of District Level TEI 

STEP 4 - User creates a National Level TEI.

STEP 5 - Map existing District Level TEIs with National Level TEIs based on Disease and if the Alerts are Active and Verified and have PHEOC status Respond. Also User in the app can select PHEOC status Respond to a District Level Alert TEI to be mapped to the corresponding National Level TEI based on disease.

STEP 6 - Pull data of active National Level TEIs

STEP 7 - Push case data of the active National Level TEIs

STEP 8 - Show cases data in active National Level TEIs visualizations

STEP 9 - User marks National Level TEI as completed. 

STEP 10 - All District Level TEIs associated with National TEI are marked as completed. 

STEP 11 - All Cases data associated with National TEI are marked as completed. 


