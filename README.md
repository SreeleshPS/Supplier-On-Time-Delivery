
# Vendor On‑Time Delivery Dataset (Public Version)

This repository contains a safe, anonymized dataset intended for academic and research use. All sensitive fields have been dummied during preprocessing.

## File Structure
```
/data
    vendor_otd_public.csv
/docs
    metadata.json
README.md
```

## Columns
- Purchase Header Number
- Order Line Created Date
- Number of Lines
- Order Line Number
- Purchase Status Name
- Site
- Site Key
- Warehouse Key
- Item Key
- Item Name
- Item Status Code
- Supplier Key
- Supplier Name
- Procurement Category Hierarchy - Main Category
- Procurement Category Hierarchy - Sub Category
- Requested Delivery Date
- First Confirmed Delivery Date
- Last Confirmed Delivery Date
- New Physical Date
- Days diff between Physical Date and Requested date
- OTD Status Wrf. Requested Date
- Days diff between Physical Date and First confirmed date
- OTD Status Wrf. First Confirmed Date
- Days diff between Physical Date and Last confirmed date
- OTD Status Wrf. Last Confirmed Date
- Days diff to Leadtimedate
- OTD Status Wrf. DOS Leadtime Date
- Supplier Group Name
- Inventory Location ID
- Employee Buyer ID

## On-Time Delivery Indicators
Multiple OTD fields are included:
- OTD Status Wrf. Requested Date
- OTD Status Wrf. First Confirmed Date
- OTD Status Wrf. Last Confirmed Date
- OTD Status Wrf. DOS Leadtime Date

## License
Released under **CC BY 4.0**.
