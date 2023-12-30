- Go to appsettings.js and add connection

```
"ConnectionStrings": {
  "DefaultConnection": "Server=(Localdb)\\MSSQLLocalDB;Database=Coupon;Trusted_Connection=True;TrustServerCertificate=True;Integrated Security=true"
}
```

- Go to Program.cs

```
// Add services to the container.
builder.Services.AddDbContext<AppDbContext>(option =>
{
    option.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection"));
});
```

- Go to Tools->Nuget Package Manager->Package Manager Console

```
add-migration AddCouponToDb
update-database
```



