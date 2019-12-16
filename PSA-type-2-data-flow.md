XXX->XXX_STG->V_XXX_MTA->XXX_CDC->XXX_LOG->XXX_LOGCURRENT


**XXX**

Data 1 to 1 from source system, with 3 technical fields:

LOAD_DTS

FILE_TRANSFER_DATE

FILE_NAME



**XXX_STG**

If 3 technical fields missed, will be added here.

Also add another 2 technical fields:

SEQUENCE_NO

SESSION_DTS



**V_XXX_MTA**

Technical fields added:

HK

HF

HD



**XXX_CDC**

Changed data from source, marked as I U and D.




**XXX_LOG**

All archived data into history.




**V_XXX_LOGCURRENT**

Latest version of LOG table.

