# EntityBase

All entity must be derived from this class. Class which holds table & column info as Properties. Can be configured using attributes.

## Properties

Class has following default properties:-

* KeyId - Default Primary Key property. Get/Set Property defined with [PrimaryKey] attribute in derived class.
* IsActive - Record Active status. Auto populated at the time of Insert & soft delete.
* VersionNo - Row version auto populated. Used for concurrency check
* CreatedOn - Record created date & time. Auto populated
* CreatedBy - Record created by. Set this property before insert
* UpdatedOn - Record updated date & time. Auto populated
* UpdatedBy - Record created by. Set this property before update/delete

``` csharp
public class City : EntityBase
{
    [PrimaryKey(true)]
    public long Id { get; set; }
    public string Name { get; set; }
    public string State { get; set; }
}
```

## Attributes

### TableAttribute (On Class)

Optional attribute on class.

* Schema - Optional. Schema name for the entity table
* Name - Table name for the entity. When no value provided Class name will be used as table name.
* NoVersionNo - Default False. When table doesn't have VersionNo column
* NoIsActive - Default False. When table doesn't have IsActive column
* NoCreatedOn - Default False. When table doesn't have CreatedOn column
* NoCreatedBy - Default False. When table doesn't have CreatedBy column
* NoUpdatedOn - Default False. When table doesn't have UpdatedOn column
* NoUpdatedBy - Default False. When table doesn't have UpdatedBy column
* NeedsHistory - Default True. When History is required for the table

``` csharp
[Table(NeedsHistory=true, Schema="dbo", Name="tblCity", NoIsActive=true)]
public class City : EntityBase
{
    public long Id { get; set; }
    public string Name { get; set; }
    public string State { get; set; }
}
```

### PrimaryKeyAttribute (On Property)

To know Primary Key Property of an Entity. To be applied on Property. Only one property per class with this attribute is Supported. Composite Primary is not yet supported.

* IsIdentity - Default True. Primary Key column is Identity/Auto generated column or False when primary key is generated manually.

``` csharp
public class City : EntityBase
{
    [PrimaryKey(true)]
    public long Id { get; set; }
    public string Name { get; set; }
    public string State { get; set; }
}
```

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

