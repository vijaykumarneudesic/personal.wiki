# **Platform Requirements:**
.NET Core 3.0, Visual Studio 2019, Azure Subscription

# **Azure Components:**
* Azure Cosmos Db
* Azure Function
* Application Insight
* Azure Key Vault
* Azure Table Storage

# **Implementation:**
For ETL process scheduling, there are 4 azure functions to load data for ADOC, MDOC and MS County data. These functions run in cloud as per schedule configured in host.json file.
### **1. Import Adoc Inmate Data** (ImportAdocInmateData.cs)
Importing data for Adoc report (AL) is two step process. First data is copied from UnitedStates_Inmate (sequentum-ingest) to UnitedStates_Inmate (pbie-dashboardsqlapi). Subsequent Run copy updates from UnitedStates_Inmate_Change_Tracking (sequentum-ingest). Second step sends the new case numbers to Sequentum through api call.
### **2. Import Adoc Court Data** (ImportAdocCourtData.cs)
Once Sequentum process copy cases to Alabama_Court (sequentum-ingest), ImportAdocCourtData copy case details to UnitedStates_Inmate (pbie-dashboardsqlapi)
### **3. Import Mdoc Inmate Data** (ImportMdocInmateData.cs)
For MDOC report, data is copied (MS) from UnitedStates_Inmate (sequentum-ingest) to UnitedStates_Inmate_MS_Level (pbie-dashboardsqlapi). Subsequent Run copy updates from UnitedStates_Inmate_Change_Tracking (sequentum-ingest)
### **4. Import MS County Data** (ImportMSCountyData.cs)
For Individual MS County report, data is copied from UnitedStates_Inmate (sequentum-ingest) to UnitedStates_Inmate_MS_County (pbie-dashboardsqlapi). Subsequent Run copy updates from UnitedStates_Inmate_Change_Tracking (sequentum-ingest)
