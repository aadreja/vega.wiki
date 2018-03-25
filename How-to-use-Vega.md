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

Entity class must be derived from EntityBase class following by setting Table & Field attributes. [PrimaryKey(true)] attribute to set Property is primary key and auto generated (Identity) field.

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
     int result = (int)countryRepo.Add(country);
}
``` 

## b) Update

Create Entity & set properties with Primary Key field for update. Create a connection object, pass it to Repository & call Update method which will return True if record successfully updated or False.

``` csharp

Country country = new Country()
{
    Id = 1,
    Name = "India",
    ShortCode = "IN",
    UpdatedBy = 1  //user id updated record
};

using (SqlConnection connection = new SqlConnection(conString))
{
     Repository<Country> countryRepo = new Repository<Country>(connection);
     bool result = countryRepo.Update(country);
}
``` 

## c) Delete

To delete - create a connection object, pass it to repository & call Delete method with RecordId & Updated By which will return True if record successfully deleted or False.


``` csharp

using (SqlConnection connection = new SqlConnection(conString))
{
     Repository<Country> countryRepo = new Repository<Country>(connection);
     bool result = countryRepo.Delete(1, 1);
}
``` 

## d) ReadOne

To Read one record - create a connection object, pass it to repository & call ReadOne method with RecordId which will return Record object.

using (SqlConnection connection = new SqlConnection(conString))
{
    Repository<Country> countryRepo = new Repository<Country>(connection);
    Country result = countryRepo.ReadOne(countryId);
}

``` csharp

using (SqlConnection connection = new SqlConnection(conString))
{
     Repository<Country> countryRepo = new Repository<Country>(connection);
     bool result = countryRepo.Delete(1, 1);
}
``` 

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