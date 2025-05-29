# Pallet Voyage Allocation

Those familiar with electronic transmission data will understand the challenges of data quality in EDI files. At Agrihub, our goal is to assign each pallet to the correct vessel. In this section, we explain how we handle vessel assignment and address various edge cases.

## 📚 Data Sources

We use four primary sources:

1. **Railings (RL) and Dispatch (PO) transmission files**  
2. **Mate’s Receipt (MT) transmission files**  
3. **Navis container movements**  
4. **Port sail dates**

We also use several complementary tables in our system to clean and map the data. This is necessary to standardise raw data submitted with spelling errors or inconsistent capitalisation. Many of the fields required for assigning a pallet to a specific sail date are free-text fields:

- Vessel name mapping  
- Port proximity to dispatch location mapping (_more on this in a bit!_)

When a pallet is dispatched, an electronic record is sent to Agrihub. This contains all the metadata for that pallet, such as farm, commodity, variety, destination, and more.

---

## 🚚 If the Pallet Is Shipped in a Container

PO files en route to the port (containing an OK record) will include a vessel name. If the container is shipped to a South African load port, Agrihub can request a status update for that container from Transnet via their Navis system. We receive daily updates on that container, including the vessel name and departure date metadata.

## 🧊 If the Pallet Is Not Shipped in a Container but via a Reefer Vessel

Some pallets are shipped using reefer vessels. These pallets are registered in a Mate’s Receipt (MT) file, which includes a `LOAD_NAME` field containing the vessel name.

---

## 🛠️ Data Cleaning and Mapping

Once the vessel name is received from Navis or the source files, we clean it. Unfortunately, vessel name fields are often free-text entries in the source systems. Agrihub applies various mapping mechanisms—such as fuzzy search—but this remains a manual step we review daily. The cleaned vessel name is then mapped to the Sail Date table in our system.

We perform one final transformation to determine the load port. In addition to the vessel name master, Agrihub maintains a list of dispatch locations that precede vessel loading. This list allows us to estimate the load port’s proximity when a pallet is not transported in a container or when no Navis return is available.

---

## 🗓️ Sail Date Data

The Sail Date table tracks the date and time stamps of all vessels that have departed from South African ports (including Maputo and Walvis Bay). It confirms the exact sail date and time, including the **ZA departure date**—an indication of when a vessel leaves South African waters en route to its destination.

A helpful blog post explaining this process can be found [here](https://www.linkedin.com/pulse/boost-your-analytic-workflow-python-online-web-services-jolene-wium-r3zue/).

![BLOG002FIG002](https://github.com/user-attachments/assets/54fdacca-353c-45b3-a316-2b47eedc31fe)
