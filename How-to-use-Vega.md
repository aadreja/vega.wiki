Using Vega is very simple. Two classes EntityBase and Repository<T> does all work.

# EntityBase

All entity must be derived from this class. This class contains common properties below:-

* KeyId - Default Primary Key property. Get/Set Property defined with [PrimaryKey] attribute in derived class.
* IsActive - Record Active status. Auto populated at the time of Insert & soft delete.
* VersionNo - Row version auto populated. Used for concurrency check 
* CreatedOn - Record created date & time. Auto populated
* CreatedBy - Record created by. Set this property before insert
* UpdatedOn - Record updated date & time. Auto populated
* UpdatedBy - Record created by. Set this property before update/delete

Note: all properties above can be made optional defining Table Attribute on derived class.

# Repository<T>


Here is simple guide to create first entity.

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

## a) Insert

Simple create Entity & set properties for Insert. Create a connection object, pass it to Repository & call Add method which will return Id of newly create record

``` csharp

Country country = new Country()
{
    Name = "India",
    ShortCode = "IN",
    CreatedBy = 1  //user id created record
};

using (SqlConnection connection = new SqlConnection(conString))
{
     Repository<Country> countryRepo = new Repository<Country>(connection);
     return (int)countryRepo.Add(country);
}
``` 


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