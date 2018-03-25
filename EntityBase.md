# EntityBase

## Properties

All entity must be derived from this class. This class has following default properties:-

* KeyId - Default Primary Key property. Get/Set Property defined with [PrimaryKey] attribute in derived class.
* IsActive - Record Active status. Auto populated at the time of Insert & soft delete.
* VersionNo - Row version auto populated. Used for concurrency check
* CreatedOn - Record created date & time. Auto populated
* CreatedBy - Record created by. Set this property before insert
* UpdatedOn - Record updated date & time. Auto populated
* UpdatedBy - Record created by. Set this property before update/delete

## Attributes

### TableAttribute (On Class)

* Schema
* Name
* NoVersionNo
* NoIsActive - Record Active status. Auto populated at the time of Insert & soft delete.
* NoCreatedOn - Record created date & time. Auto populated
* NoCreatedBy - Record created by. Set this property before insert
* NoUpdatedOn - Record updated date & time. Auto populated
* NoUpdatedBy - Record created by. Set this property before update/delete
* NeedsHistory - 

### PrimaryKeyAttribute (On Property)

* IsIdentity

### ColumnAttribute (On Property)

* Name
* Title
* ColumnDbType
* NumericPrecision
* NumericScale
* IsAllowSorting
* IsAllowSearch

### IgnoreColumnAttribute (On Property)

* Insert
* Update
* Read

### ForeignKeyAttribute (On Property)

* SchemaName
* TableName
* ColumnName
* DisplayName
* ContainsIsActive

