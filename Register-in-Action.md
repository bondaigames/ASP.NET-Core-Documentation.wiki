- Update return value to string for Register method in IAuthService and AuthService.cs

```
using Services.AuthAPI.Models.Dto;

namespace Services.AuthAPI.Service.IService
{
    public interface IAuthService
    {
        Task<string> Register(RegistrationRequestDto registrationRequestDto);
        Task<LoginResponseDto> Login(LoginRequestDto loginRequestDto);
    }
}
```

```
public async Task<string> Register(RegistrationRequestDto registrationRequestDto)
{
    ApplicationUser user = new()
    {
        UserName = registrationRequestDto.Email,
        Email = registrationRequestDto.Email,
        NormalizedEmail = registrationRequestDto.Email.ToUpper(),
        Name = registrationRequestDto.Name,
        PhoneNumber = registrationRequestDto.PhoneNumber
    };

    try
    {
        var result = await _userManager.CreateAsync(user, registrationRequestDto.Password);
        if (result.Succeeded)
        {
            var userToReturn = _db.ApplicationUsers.First(u => u.UserName == registrationRequestDto.Email);

            UserDto userDto = new()
            {
                Email = userToReturn.Email,
                ID = userToReturn.Id,
                Name = userToReturn.Name,
                PhoneNumber = userToReturn.PhoneNumber
            };

            return "";
        }
        else
        {
            return result.Errors.FirstOrDefault().Description;
        }
    }
    catch (Exception ex)
    {

    }

    return "Error Encountered";
}
```

- Add code for register in AuthAPIController.cs

```
using Services.AuthAPI.Models.Dto;
using Services.AuthAPI.Service.IService;
using Microsoft.AspNetCore.Mvc;

namespace Services.AuthAPI.Controllers
{
    [Route("api/auth")]
    [ApiController]
    public class AuthAPIController : ControllerBase
    {
        private readonly IAuthService _authService;
        protected ResponseDto _response;

        public AuthAPIController(IAuthService authService)
        {
            _authService = authService;
            _response = new ResponseDto();
        }

        [HttpPost("register")]
        public async Task<IActionResult> Register([FromBody] RegistrationRequestDto model)
        {
            var errorMessage = await _authService.Register(model);

            if (!string.IsNullOrEmpty(errorMessage))
            {
                _response.IsSuccess = false;
                _response.Message = errorMessage;
                return BadRequest(_response);
            }

            return Ok(_response);
        }

        [HttpPost("login")]
        public async Task<IActionResult> Login()
        {
            return Ok();
        }
    }
}

```

- Add Scope for AuthService in Program.cs

```
builder.Services.AddControllers();
builder.Services.AddScoped<IAuthService, AuthService>();
```
