Vega has inbuilt methods for DDL statements.

## IsTableExists

Checks whether database table exits for current entity table

``` csharp
using (var con = new SqlConnection(connectionString))
{
    Repository<City> cityRepo = new Repository<City>(con);
    bool result = cityRepo.IsTableExists();
}
```

## CreateTable

Creates table for a given entity 

``` csharp
using (var con = new SqlConnection(connectionString))
{
    Repository<City> cityRepo = new Repository<City>(con);
    bool result = cityRepo.CreateTable();
}
```

## DropTable

Drops table for a given entity 

``` csharp
using (var con = new SqlConnection(connectionString))
{
    Repository<City> cityRepo = new Repository<City>(con);
    bool result = cityRepo.DropTable();
}
```

## CreateIndex

Create's Index on a given Entity table

``` csharp
using (var con = new SqlConnection(connectionString))
{
    Repository<City> cityRepo = new Repository<City>(con);
    bool result = cityRepo.CreateIndex("idxCityName", "name", true);
}
```