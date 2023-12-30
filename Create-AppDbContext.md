- Create **Data** folder
- Create class AppDbContext.cs

```
using Lumina.Services.CouponAPI.Models;
using Microsoft.EntityFrameworkCore;

namespace Lumina.Services.CouponAPI.Data
{
    public class AppDbContext : DbContext
    {
        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
        {
            
        }

        public DbSet<Coupon> Coupons { get; set; }
    }
}
```