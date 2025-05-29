Agrihub aggregates data from several sources to provide an accurate representation of fresh produce stock flowing through the supply chain. This section gives an overview of the data sources we use. A comprehensive source-to-target mapping is provided in our [Data Dictionary](https://github.com/agrihubsa/dwh/blob/main/AgriHub%20Data%20Dictionary.xlsx). 

## 📦 Electronic transmission data

Our primary data source is the EDI files provided by export, cold store, and pack house systems in the industry. These files contain information about a pallet—its contents, origin, and destination.

For more detail on the structure and contents of these files, refer to the following official Paltrack documentation:

- [Railings (RL) and Dispatch (PO) Transmission File Record Layout](https://helpdesk.paltrack.co.za/File/DownloadFile?downloadsId=173)
- [Stock (PS) Transmission File Record Layout](https://helpdesk.paltrack.co.za/File/DownloadFile?downloadsId=172)
- [Intake (PI) Transmission File Record Layout](https://helpdesk.paltrack.co.za/File/DownloadFile?downloadsId=171)
- [Mate’s Receipt (MT) Transmission File Record Layout](https://helpdesk.paltrack.co.za/File/DownloadFile?downloadsId=170)

## 🏗️ Navis container tracking

Agrihub is privileged to have a long-standing, trusted relationship with Transnet. We receive daily updates on container movements in the port and use these to verify when a container has reached the port and when it has sailed. This is a crucial step in confirming our data.

## 🚢 Port sail dates

All vessels departing from the ports we track are recorded in the Agrihub system. This gives us a final reference point for the exact departure time and port of each vessel. We use this to align pallets that do not have a Navis confirmation.

This is where it can get tricky—please see the [Pallet voyage allocation](https://github.com/agrihubsa/dwh/wiki/Voyage-allocation) page for more detail on this process.

## 🧮 Agrihub Census

_Section content coming soon._

## 🧑‍💻 Manual mapping tables

_Section content coming soon._
