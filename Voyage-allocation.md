Those familiar with electronic transmission data will know the nature of data quality in the EDI files. At Agrihub, we aim to assign each pallet to the correct vessel. In this section we explain how we handle vessel assignment and all the various edge cases.

We use four primary sources namely:

1. Railings (RL) and Dispatch (PO) transmission file
1. Mate’s receipt (MT) transmission file
1. Navis container movements
1. Port sail dates

We also use several complimentary tables in our system to clean and map the data. This is needed to standardise raw data that was submitted with spelling errors or inconsistent capitalisation. Many of the fields required for assigning a pallet to a specific sail date are free text fields.

* Vessel name mapping
* Port proximity to dispatch location mapping (_more on this in a bit!_)


When a pallet is dispatched, an electronic record is sent to Agrihub. This contains all the metadata for that pallet, such as farm, commodity, variety, where it is going and many more. 

---
### If the pallet is shipped in a container 🚚
PO files that is on route to the port (containing an OK record), will contain a vessel name. If the container is shipped to a South African load port, Agrihub can request a status update for that container form Transnet via their Navis system. Daily updates on that conatainer is received, containing the vessel and departure date metadata.


### If the pallet is not shipped in a container, but a reefer vessel 🧊
Some pallets are shipped in reefere vessels. These pallets are registered in a Mates Receipt file (MT), containing a LOAD_NAME field with the vessel name in. 

---


Once the vessel name is received from Navis or the source files, we have to clean it. Unfortunately vessels name fields are often free hand entries in source systems. Agrihub uses all sorts of mapping mechanisms, such as Fuzzy search, but this is remains a manual step that we have to check every day. The cleaned vessel name then maps to the Sail Date table in our system. 


We do one final transformation on the file data to find the load port. In addition to the vessel name master, Agrihub maintains a list of locations that dispatch stock before it is on boarded on a vessel. This list gives us a proximity of the load port, if the pallet is not transported in a container, or we do not have a Navis return for the container.


## Sail Date Data
The sail date table is a way of tracking date and time stamps of all the vessels that have departed South African ports (including Maputo and Walvis Bay). This confirms exact sail date and time with the ZA departure date. The ZA departure date is an indication when a vessels leaves South African waters on route to its destination. A useful blog post about this process can be found [here](https://www.linkedin.com/pulse/boost-your-analytic-workflow-python-online-web-services-jolene-wium-r3zue/).

![BLOG002FIG002](https://github.com/user-attachments/assets/54fdacca-353c-45b3-a316-2b47eedc31fe)

