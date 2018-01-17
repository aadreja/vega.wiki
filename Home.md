# Getting Started

## Install from Nuget
To get the .NET 4.0 or .NET Standard version of the Vega:
```
Install-Package Vega
```

## How to Create Entity

``` csharp
[Table(NeedsHistory = false)]
public class Country : EntityBase
{
    [PrimaryKey(true)]
    public long Id { get; set; }
    public string Name { get; set; }
    public string ShortCode { get; set; }
}