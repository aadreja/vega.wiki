## IsVirtualForeignKeyViolation

Explicitly check Foreign Key violations. Throws error with details of violation or False if no violation.

``` csharp
using (var con = new SqlConnection(connectionString))
{
    Repository<City> cityRepo = new Repository<City>(con);
    bool result = cityRepo.IsVirtualForeignKeyViolation(1);
}
```

## Query

Query Repository method executes query with parameters and returns first column of first retrieved row in a given type. Useful when one column value is needed

``` csharp
using (var con = new SqlConnection(connectionString))
{
    Repository<City> cityRepo = new Repository<City>(con);
    decimal latitude = cityRepo.Query<decimal>("SELECT latitude FROM city WHERE Name=@Name", new { Name = "Ahmedabad" });
}
```


## ExecuteNonQuery

ExecuteNonQuery Repository method. Works same as IDbCommand.ExecuteNonQuery()

``` csharp
using (var con = new SqlConnection(connectionString))
{
    Repository<User> master = new Repository<User>(con);
    master.ExecuteNonQuery("UPDATE users SET isactive=1"));
}
```

## ExecuteScalar

ExecuteScalar Repository method. Works same as IDbCommand.ExecuteScalar()

``` csharp
using (var con = new SqlConnection(connectionString))
{
    Repository<User> master = new Repository<User>(con);
    master.ExecuteScalar("SELECT 1"));
}
```

## ExecuteDataSet

ExecuteDataSet Repository method. Works same as DbDataAdapter.Fill()

``` csharp
using (var con = new SqlConnection(connectionString))
{
    Repository<User> master = new Repository<User>(con);
    DataSet result = master.ExecuteDataSet("SELECT 1"));
}
```