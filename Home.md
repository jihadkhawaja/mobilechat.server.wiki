# Documentation

## Requirements
- **dotnet 6.0 or above**
- **ASP.NET and web development** workload
- [PostgreSQL (Npgsql)](https://www.postgresql.org/), more will be supported soon (Required)
- [pgAdmin](https://www.pgadmin.org/) to view and edit the PostgreSQL database (optional)

## Usage
**appsettings.json**
```
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=5432;User Id=postgres;Password=yourpassword;Database=mobilechatdb;"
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
//mobile chat service
builder.Services.AddMobileChatServices(builder.Configuration);

...

app.UseCors("CorsPolicy");

//add it after cors or before app.Run();
//set to true to use JWT authentication
app.UseMobileChatServices(false);
```
Open **Package Manager Console** (Ctrl+`)
```
//add database migration
Add-Migration init
```
Or CLI
```
dotnet ef migrations add init
```