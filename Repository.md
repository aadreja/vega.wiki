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


