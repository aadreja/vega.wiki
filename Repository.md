Core class performs all operations. Vega uses extensive caching to get Fastest Performance. Here is the guidelines to use Repository. 

Create Repository<T> object where T is class derived from EntityBase, pass the connection and perform operations.

# Add

To add record use Add method of repository.

``` csharp
City city = new City()
{
    Name = "Ahmedabad",
    State = "GU",
    CountryId = 1,
    Longitude = 100.23m,
    Latitude = 123.23m,
    CreatedBy = 1
};

using (SqlConnection con = new SqlConnection(connectionString))
{
     Repository<City> cityRepo = new Repository<City>(con);
     city.Id = (long)cityRepo.Add(city);
}
```
Note: to add record with specific column use Add(T entity, string columns) method.

# Update

To update record use Update method of repository.

``` csharp
City city = new City()
{
    Id = 1,
    Name = "Ahmedabad",
    State = "GU",
    CountryId = 1,
    Longitude = 102.23m,
    Latitude = 124.23m,
    UpdatedBy = 1
};

using (SqlConnection con = new SqlConnection(connectionString))
{
     Repository<City> cityRepo = new Repository<City>(con);
     bool result = cityRepo.Update(city);
}
```
Note: to update record with specific column use Update(T entity, string columns) method.

# Delete

To delete record use Delete method of repository. Soft Delete if Entity contains IsActive column.

``` csharp
//soft delete 
using (SqlConnection con = new SqlConnection(connectionString))
{
     Repository<City> cityRepo = new Repository<City>(con);
     bool result = cityRepo.Delete(1, 1); //Record Id & User Id
}

//hard delete 
using (SqlConnection con = new SqlConnection(connectionString))
{
     Repository<City> cityRepo = new Repository<City>(con);
     bool result = cityRepo.HardDelete(1, 1); //Record Id & User Id
}
```
Note: This method performs SoftDelete when IsActive property is defined. Use HardDelete method to perform Hard Delete

# Read
## Read One Record

Reads first record with specified criteria & converts it to object.

``` csharp

//read one with specified id
using (SqlConnection con = new SqlConnection(connectionString))
{
     Repository<City> cityRepo = new Repository<City>(con);
     City city = cityRepo.ReadOne(1); //Record Id
}

//read one with specified dynamic criteria
using (SqlConnection con = new SqlConnection(connectionString))
{
     Repository<City> cityRepo = new Repository<City>(con);
     City city = cityRepo.ReadOne("Name=@Name", new { Name = "Ahmedabad" }); //Dynamic criteria
}

```

## Read List

Reads all records with specified criteria & converts it to enumerable object which can be converted to List.

``` csharp
//read all records
using (SqlConnection con = new SqlConnection(connectionString))
{
     Repository<City> cityRepo = new Repository<City>(con);
     List<City> cityList  = cityRepo.ReadAll().ToList();
}

//read all with specified dynamic criteria
using (SqlConnection con = new SqlConnection(connectionString))
{
     Repository<City> cityRepo = new Repository<City>(con);
     List<City> cityList = cityRepo.ReadAll("Name=@Name", new { Name = "Ahmedabad" }).ToList(); //Dynamic criteria
}

```

## Read Paged

Reads all records with server side paging, specified criteria & converts it to enumerable object which can be converted to List.

``` csharp
//read all records (name column) of page no 1 with page size 5
using (SqlConnection con = new SqlConnection(connectionString))
{
     Repository<City> cityRepo = new Repository<City>(con);
     List<City> cityList = cityRepo.ReadAllPaged("name", 1, 5).ToList();
}

//read all with specified dynamic criteria
using (SqlConnection con = new SqlConnection(connectionString))
{
     Repository<City> cityRepo = new Repository<City>(con);
     List<City> cityList = cityRepo.ReadAllPaged("name", 1, 5, null, "State=@State", new { State = "GU" }).ToList(); //Dynamic criteria
}

```