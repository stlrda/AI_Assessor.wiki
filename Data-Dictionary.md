Where we can define fields in the dataset.

## prcl.mdb
Contains a critical table 'Prcl' which lists all current parcels in the City of St. Louis.
It is also the only table so far that contains corresponding entries of each of these parcel ID fields.

![ParcelId Table Screenshot](https://github.com/stlrda/regional_entity_db/blob/master/Wiki%20Images/ParcelIds_v2.PNG?raw=true)

To create ParcelId fields from fields that create it, we wrote a simple SQL query (feel free to adapt it)

```"SELECT Parcel , Replace(CStr(Format(CityBlock, "0000.00")) + CStr(Format(Parcel, "0000")) + CStr(OwnerCode),".","") AS ParcelIDAttempt, ParcelId FROM Prcl"```



### Open Questions:

**What are FirstDate, LastDate, LastUpDate (see prcl.mdb)**

**What is CdAttrTypeNum all about?**

