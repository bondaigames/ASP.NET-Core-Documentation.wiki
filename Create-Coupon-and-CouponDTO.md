- Create Coupon.cs in Model

using System.ComponentModel.DataAnnotations;

`namespace Services.CouponAPI.Models`
`{`
    `public class Coupon`
    `{`
        `[Key]`
        `public int CouponId { get; set; }`
        `[Required]`
        `public string CouponCode { get; set; }`
        `[Required]`
        `public double DiscountAmount { get; set; }`
        `public int MinAmount { get; set; }`
    `}`
`}`

- Create CouponDto.cs in Model\Dto

`using System.ComponentModel.DataAnnotations;

namespace Services.CouponAPI.Models.Dto
{
    public class CouponDto
    {
        public int CouponId { get; set; }
        public string CouponCode { get; set; }
        public double DiscountAmount { get; set; }
        public int MinAmount { get; set; }
    }
}
`