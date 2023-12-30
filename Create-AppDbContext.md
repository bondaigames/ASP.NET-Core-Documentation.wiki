- Create **Data** folder
- Create class AppDbContext.cs

```
using Services.CouponAPI.Models;
using Microsoft.EntityFrameworkCore;

namespace Services.CouponAPI.Data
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