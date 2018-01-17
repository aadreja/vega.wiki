# Getting Started

## Install from Nuget
To get the .NET 4.0 or .NET Standard version of the Vega:
```
Install-Package Vega
```

## How to Create Entity

``` csharp
using Vega;

//Entity Class
[Table(NeedsHistory = true)]
public class Country : EntityBase
{
    [PrimaryKey(true)]
    public long Id { get; set; }
    public string Name { get; set; }
    public string ShortCode { get; set; }
}

//Insert, Update, Delete & Read Operation Class
public class CountryRepo
{
    public void Add() {
        Country country = new Country
        {
           Name = "India",
           ShortCode = "IN",
        };
        
        using(SqlConnection connection = new SqlConnection("Data Source=.;Initial Catalog=tempdb;Integrated Security=True") {
            Repository<Country> countryRepo = new Repository<Country>(connection);
            var id = countryRepo.Add(country);
        }
   }

    public void Update() {
       using(SqlConnection connection = new SqlConnection("Data Source=.;Initial Catalog=tempdb;Integrated Security=True") {
           Repository<Country> countryRepo = new Repository<Country>(connection);
           country = countryRepo.ReadOne(1); //country id 1 as parameter
            country.Name = "India"; //update values
          var result = countryRepo.Update(country);
    }
   }

   public void Delete() {
using(SqlConnection connection = new SqlConnection("Data Source=.;Initial Catalog=tempdb;Integrated Security=True") {
          Repository<Country> countryRepo = new Repository<Country>(connection);
          var result = countryRepo.Delete(1);
      }
   }
}