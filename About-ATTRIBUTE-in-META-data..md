**ATTRIBUTE**

ATTRIBUTE table is to store information schema information from source table, including data type, length, which field, and also which database.

In the table configuration added, including:

PK, BK, now in my generator it is same. Field to use to generate hash key.

DI, descriptive information. Fields to generate hash full and hash diff information.



**ATTRIBUTE_LANDING**

This is another table ATTRIBUTE_LANDING. The table is designed for a scenario that, when the ETL tool is impossible to load the data with data type as we expected, we need to do a data type convert.

So the ETL loaded table type will be defined here. 



**V_ATTRIBUTE**

Then with another view, V_ATTRIBUTE, this will make ATTRIBUTE left join ATTRIBUTE_LANDING, to help the generator to know if the fields needed to be converted.
