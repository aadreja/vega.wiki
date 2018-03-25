Core class performs all operations. Vega uses extensive caching to get Fastest Performance. Here is the guidelines to use Repository. 

Create Repository<T> object where T is class derived from EntityBase, pass the connection and perform operations.

# Add operation

To add record use Add method of repository

``` csharp
City city = new City()
{
    Name = Common.Random(10),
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

