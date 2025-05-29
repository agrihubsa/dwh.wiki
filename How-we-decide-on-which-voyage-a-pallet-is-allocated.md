# 🚢 Pallet voyage allocation
Those familiar with electronic transmission data will know the data quality in the EDI files. At Agrihub, we aim to assign each pallet to the correct vessel In this section we explain how we handle vessel assignment and all the various edge cases.

## Data sources
We use three primary sources namely:

1. EDI transmission files / data
1. Navis container movements
1. Port sail dates

However, we also use several complimentary tables in our system to clean and map the data. This is needed to standardise raw data that was submitted with spelling errors or inconsistent capitalisation. Many of the fields required for assigning a pallet to a specific sail date are free text fields.

* Vessel name mapping
* Derive load port from a list of destination locations