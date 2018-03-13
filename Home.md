# Getting Started

## Install from Nuget
To get the .NET 4.0 or .NET Standard version of the Vega:
```
Install-Package Vega
```

## How to use Vega

``` csharp
using System.Collections.Generic;
using System.Data.SqlClient;
using System.Linq;
using Vega;

//Entity Class
[Table(NeedsHistory = true)]
public class Country : EntityBase
{
    [PrimaryKey(true)]
    public int Id { get; set; }
    public string Name { get; set; }
    public string ShortCode { get; set; }
}

//Insert, Update, Delete & Read Operation Class
public class CountryRepo
{
    string conString = "Data Source=.;Initial Catalog=tempdb;Integrated Security=True";

    public int Add(Country country)
    {
        using (SqlConnection connection = new SqlConnection(conString))
        {
            Repository<Country> countryRepo = new Repository<Country>(connection);
            return (int)countryRepo.Add(country);
        }
    }

    public bool Update(Country country)
    {
        using (SqlConnection connection = new SqlConnection(conString))
        {
            Repository<Country> countryRepo = new Repository<Country>(connection);
            return countryRepo.Update(country);
        }
    }

    public bool Delete(int countryId, int updatedBy)
    {
        using (SqlConnection connection = new SqlConnection(conString))
        {
            Repository<Country> countryRepo = new Repository<Country>(connection);
            return countryRepo.Delete(countryId, updatedBy);
        }
    }

    public Country ReadOne(int countryId)
    {
        using (SqlConnection connection = new SqlConnection(conString))
        {
            Repository<Country> countryRepo = new Repository<Country>(connection);
            return countryRepo.ReadOne(countryId);
        }
    }

    public List<Country> ReadAll()
    {
        using (SqlConnection connection = new SqlConnection(conString))
        {
            Repository<Country> countryRepo = new Repository<Country>(connection);
            return countryRepo.ReadAll().ToList();
        }
    }
}

public class Demo
{
    public void Do()
    {
        
        CountryRepo cr = new CountryRepo();

        //Add
        Country country = new Country()
        {
            Name = "India",
            ShortCode = "IN",
            CreatedBy = 1  //user id created record
        };
        country.Id = cr.Add(country);

        //update
        country.ShortCode = "IND";
        country.UpdatedBy = 1; //user id updated record
        cr.Update(country);

        //read one
        country = cr.ReadOne(country.Id);

        //read all
        List<Country> lstCountry = cr.ReadAll();

        //delete
        cr.Delete(country.Id, 1);
    }
}