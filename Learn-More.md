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