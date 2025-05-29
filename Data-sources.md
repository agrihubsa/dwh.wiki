Agrihub aggregates data from several sources to ensure can give an accurate representation of fresh produce stock flowing through the supply chain. These are the data sources we use. A comrehensive source to target mapping is provided in our [Data Dictionary](https://github.com/agrihubsa/dwh/blob/main/AgriHub%20Data%20Dictionary.xlsx), maintained in source control for you to always have the latest version. 

## 📦 Electronic transmission data

Our main data source is the EDI files provided by export, cold store and pack house systems in the industry. These contain information about a pallet - its content, origin and destination. 

For more detail on the structure and contents of these files, refer to the following official Paltrack documentation:

- [Railings(RL) and Dispatch(PO) Transmission File Record Layout](https://helpdesk.paltrack.co.za/File/DownloadFile?downloadsId=173)
- [Stock(PS) Transmission File Record Layout](https://helpdesk.paltrack.co.za/File/DownloadFile?downloadsId=172)
- [Intake (PI) Transmission File Record Layout](https://helpdesk.paltrack.co.za/File/DownloadFile?downloadsId=171)
- [Mates Receipt(MT)Transmission File Record Layout](https://helpdesk.paltrack.co.za/File/DownloadFile?downloadsId=170)


## 🏗️ Navis container tracking

Agrihub is priveledged to have a long standing, trusted relationship with Transnet. We receive daily updates on container movements in the port and use this to verify when a container has reached the port and then sailed. This is a crucial step in confirming our data. 

## 🚢 Port sail dates

All vessels departing one of the ports we track are recorded in the Agrihub system. This gives us a final reference point for the exact time and port each vessel sails. We use this to align the pallets that does not have a Navis confirmation.

This is where it can get tricky - please see the [Pallet voyage allocation](https://github.com/agrihubsa/dwh/wiki/Voyage-allocation) page for more detail on this process.

## 🧮 Agrihub Census

## 🧑‍💻 Manual mapping tables


