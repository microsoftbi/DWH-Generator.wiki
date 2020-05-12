**LOAD_DTS**

When the data loaded into the table, use GETDATE() as default.

**FILE_TRANSFER_DTS**

When the file is generated/imported from source system. Need to be provided in source system.

[Wade note], in future version, this should be named as TRANSFER_DATE.

**FULLY_QUALIFIED_FILE_NAME**

For flat files, file name need to be provided.

If not, just put table name as default value.

[Wade note], in future version, this should be empty for database direct connect.

**REC_SRC**

Record source, to store information about the data is from which data source.