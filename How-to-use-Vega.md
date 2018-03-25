Using Vega is very simple. Two classes EntityBase and Repository<T> does all work.

# EntityBase



# Repository<T>

## 1) Create Entity class 

Entity class must be derived from EntityBase class following by setting Table & Field attributes.

``` csharp
[Table(NeedsHistory = true)]
public class Country : EntityBase
{
    [PrimaryKey(true)]
    public int Id { get; set; }
    public string Name { get; set; }
    public string ShortCode { get; set; }
}
```

## 2) CRUD operation

You may wish to create a class for CRUD operation or write inline code to perform CRUD operation

``` csharp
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
```