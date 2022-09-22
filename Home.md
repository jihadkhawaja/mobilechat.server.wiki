# Documentation

## Requirements
- **dotnet 6.0 or above**
- **ASP.NET and web development** workload
- [PostgreSQL (Npgsql)](https://www.postgresql.org/) or your preferred database engine, more will be supported soon! (Required)
- [pgAdmin](https://www.pgadmin.org/) to view and edit the PostgreSQL database (optional)

## Usage
**appsettings.json**
```
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=5432;User Id=postgres;Password=yourpassword;Database=mobilechatdb;"
  },
  "Secrets": {
    "Jwt": "your-token-here-not-less-than-16-character"
  }
```
**Program.cs**
```
//mobile chat service
builder.Services.AddMobileChatServices(builder.Configuration);

...

app.UseAuthentication();
app.UseAuthorization();

//hubs
app.MapHub<ChatHub>("/chathub");
```