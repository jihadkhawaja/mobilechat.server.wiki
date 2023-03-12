# Documentation

## Requirements
- **dotnet 6.0 or above**
- **ASP.NET and web development** workload
- [PostgreSQL (Npgsql)](https://www.postgresql.org/) Or [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (Required)
- [pgAdmin](https://www.pgadmin.org/) Or [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) to view and edit the database (optional)

## Usage
**appsettings.json**

If you're using Sql Server your appropriate connection strings and select SqlServer instead of Postgres in your startup class in services.AddMobileChatServices(...).
```
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=5432;User Id=postgres;Password=yourpassword;Database=mobilechatdb;"
  },
  "Secrets": {
    "Jwt": "your-secret-key-here-not-less-than-16-character"
  }
```
You can use multiple connection string and use "ChatDefaultConnection" when you AddMobileChatServices for example
```
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=5432;User Id=postgres;Password=yourpassword;Database=yourdbname;",
    "ChatDefaultConnection": "Server=localhost;Port=5432;User Id=postgres;Password=yourpassword;Database=mobilechatdb;"
  },
  "Secrets": {
    "Jwt": "your-secret-key-here-not-less-than-16-character"
  }
```
**Program.cs**
```
using jihadkhawaja.mobilechat.server.Hubs;
```
```
/*

Mobile chat service

- Change Postgres to SqlServer if you're using MSSQL
- Change Program to your main server application execution class (Program or Startup class)
- Set auto migration to true to use auto database migration
- Set JWT authentication to true to allow only authenticated and authorized users
- Make sure you have your secrets in the appsettings json file.
- Set your connection string for example "ChatDefaultConnection" (by default is "DefaultConnection")

*/
builder.Services.AddMobileChatServices(
    builder.Configuration, 
    typeof(Program), 
    ServiceCollectionEx.DatabaseEnum.Postgres,
    false, false, "DefaultConnection"
    );

...

app.UseCors("CorsPolicy");

//add it after cors or before app.Run();
app.UseMobileChatServices();
```
Open **Package Manager Console** (Ctrl+`)
```
//add database migration
Add-Migration init
```
```
//in case of multiple data context use
Add-Migration init -context DataContext

//make sure your previous DataContext is named differently
```
Or CLI
```
dotnet ef migrations add init
```
Updating the database can be automated by setting autoMigrateDatabase param to true or you can do it manually using
```
Update-Database
```
Or CLI
```
dotnet ef database update
```