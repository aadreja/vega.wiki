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
[Table(NeedsHistory=true, Schema="dbo", Name="tblCity", NoIsActive=true)]
public class City : EntityBase
{
    [PrimaryKey(true)]
    public long Id { get; set; }
    public string Name { get; set; }
    public string State { get; set; }
}
```

### ColumnAttribute (On Property)

ColumnAttribute on Property can be defined to configure column details

* Name - Name of column if different than Property Name
* Title - Column title will be used to set Title and Throw exceptions
* ColumnDbType - To explicitly define Column dbtype when default .net type to dbtype conversion is not needed.
* NumericPrecision - To explicitly define NumericPrecision/Size of Column
* NumericScale - To explicitly define NumericScale value for Numeric Columns

``` csharp
[Table(NeedsHistory=true, Schema="dbo", Name="tblCity", NoIsActive=true)]
public class City : EntityBase
{
    [PrimaryKey(true)]
    public long Id { get; set; }
    [Column(Name="CityName", Title="City Name", ColumnDbType = DbType.String, NumericPrecision = 4000)]
    public string Name { get; set; }
    [Column(ColumnDbType = DbType.String, NumericPrecision = 50)]
    public string State { get; set; }
    [Column(ColumnDbType = DbType.Decimal, NumericPrecision = 10, NumericScale = 2)]
    public decimal Longitude { get; set; }
    [Column(ColumnDbType = DbType.Decimal, NumericPrecision = 10, NumericScale = 2)]
    public decimal Latitude { get; set; }
}
```

### IgnoreColumnAttribute (On Property)

Use this attribute when you want to exclude Property during Insert, Update or Read operation

* Insert - Ignore Property on Insert
* Update - Ignore Property on Update
* Read - Ignore Property on Read

``` csharp
[Table(NeedsHistory=true, Schema="dbo", Name="tblCity", NoIsActive=true)]
public class City : EntityBase
{
    [PrimaryKey(true)]
    public long Id { get; set; }
    [Column(Name="CityName", Title="City Name", ColumnDbType = DbType.String, NumericPrecision = 4000)]
    public string Name { get; set; }
    [Column(ColumnDbType = DbType.String, NumericPrecision = 50)]
    public string State { get; set; }
    [Column(ColumnDbType = DbType.Decimal, NumericPrecision = 10, NumericScale = 2)]
    public decimal Longitude { get; set; }
    [Column(ColumnDbType = DbType.Decimal, NumericPrecision = 10, NumericScale = 2)]
    public decimal Latitude { get; set; }
    [IgnoreColumn(false, true, false)]
    public int CountryId { get; set; }
    [IgnoreColumn(true)]
    public string CountryName { get; set; }
}
```

### ForeignKeyAttribute (On Property)

Can be used when Foreign keys not defined on database table but still want to check database integrity on Hard/Soft Delete define. To be defined on PrimaryKey Property. 

Note: Attribute defined on NonPrimaryKey properties will be ignored

* SchemaName - Optional Schema name of Referenced table
* TableName - Reference table name
* ColumnName - Reference column name
* DisplayName - Optional - Display Name used while throwing ForeignKey violation errors.
* ContainsIsActive - Optional - Reference table contains IsActive column

``` csharp
[Table(Name = "Users", NoIsActive = true)]
public class User : EntityBase
{
    [PrimaryKey(true)]
    [ForeignKey("city", "createdby", true)]
    [ForeignKey("city", "updatedby", true)]
    [ForeignKey("country", "createdby", true)]
    [ForeignKey("country", "updatedby", true)]
    public Int16 Id { get; set; }
    public string Username { get; set; }
}
```
