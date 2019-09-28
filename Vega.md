Using Vega is very simple.

# Repository<T>

Here is simple guide to create first entity.

## 1) Create Entity

Entity class following by setting Table & Field attributes. [PrimaryKey(true)] attribute to set Property is primary key and if auto generated field set PrimaryKey(true) else PrimaryKey(false).

``` csharp
public class Country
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

Create object of Entity with desired values. Create a connection object, pass it to Repository & call Add method which will return Id of newly create record

``` csharp

Country country = new Country()
{
    Name = "India",
    ShortCode = "IN",
};

using (SqlConnection connection = new SqlConnection(conString))
{
     Repository<Country> countryRepo = new Repository<Country>(connection);
     int result = (int)countryRepo.Add(country);
}
``` 

## b) Update

Create object of Entity with desired values. Set Primary Key field to update specific record. Create a connection object, pass it to Repository & call Update method which will return True if record successfully updated or False.

``` csharp

Country country = new Country()
{
    Id = 1,
    Name = "India",
    ShortCode = "IN",
};

using (SqlConnection connection = new SqlConnection(conString))
{
     Repository<Country> countryRepo = new Repository<Country>(connection);
     bool result = countryRepo.Update(country);
}
``` 

## c) Delete

To delete - create a connection object, pass it to repository & call Delete method with RecordId which will return True if record successfully deleted or False.


``` csharp

using (SqlConnection connection = new SqlConnection(conString))
{
     Repository<Country> countryRepo = new Repository<Country>(connection);
     bool result = countryRepo.Delete(1);
}
``` 

## d) ReadOne

To Read one record - create a connection object, pass it to repository & call ReadOne method with RecordId which will return Record object.

``` csharp
using (SqlConnection connection = new SqlConnection(conString))
{
    Repository<Country> countryRepo = new Repository<Country>(connection);
    Country result = countryRepo.ReadOne(countryId);
}
```

## e) ReadAll

To Read All records - create a connection object, pass it to repository & call ReadAll method which will return IEnumerable list of all Records.

``` csharp
using (SqlConnection connection = new SqlConnection(conString))
{
    Repository<Country> countryRepo = new Repository<Country>(connection);
    List<Country> result = countryRepo.ReadAll().ToList();
}
```

# EntityBase - Optional abstract class with common attributes.

All entity may be derived from EntityBase. This class contains common properties below:-

* IsActive - Record Active status. Auto populated at the time of Insert & soft delete.
* VersionNo - Row version auto populated. Used for concurrency check 
* CreatedOn - Record created date & time. Auto populated
* CreatedBy - Record created by. Set this property before insert
* UpdatedOn - Record updated date & time. Auto populated
* UpdatedBy - Record created by. Set this property before update/delete

Note: all properties above can be made optional defining Table Attribute on derived class.