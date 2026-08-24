# Data validation vs Data verification

|  Feature | Data validation  |  Data verification |
|---|---|---|
|Primary Goal | Check structural shape and data formats | Check business rules and truth metrics |
|Context | Independent of application state | Dependent on context or external databases. |
|Questions Asked | Is email a string?" or "Is age a number?" | Is this email registered?" or "Is the user over 18?" |
|Execution Phase | At the boundaries (API entry, Form submit) | In the domain layer (Services, Use Cases) |
|Layer Location | Controller (@RestController, @Valid) | Service (@Service, Domain Models) |
|Fail Mechanism | Throws MethodArgumentNotValidException (400 Bad Request) | Throws custom Domain Exceptions (e.g., 409 Conflict, 422 Unprocessable) |


## Data validation
```
import jakarta.validation.constraints.*;

public class UserRegisterDto {

    @NotBlank(message = "Username cannot be empty")
    @Size(min = 3, max = 20, message = "Username must be between 3 and 20 characters")
    private String username;

    @NotBlank(message = "Email cannot be empty")
    @Email(message = "Invalid email format")
    private String email;

    @NotNull(message = "Age is required")
    @Min(value = 18, message = "Age must be at least 18")
    private Integer age;

    // Getters, Setters, and Constructors
}
```

Controller
```
@RestController
@RequestMapping("/api/users")
public class UserController {

    @PostMapping("/register")
    public ResponseEntity<String> registerUser(@Valid @RequestBody UserRegisterDto dto) {
        // If execution gets here, the structural validation HAS passed.
        return ResponseEntity.ok("User structure is valid!");
    }
}
```

## Data verification

Service
```
@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public void verifyAndCreateUser(UserRegisterDto dto) {
        // Business Verification Rule 1: Contextual state check against database
        if (userRepository.existsByEmail(dto.getEmail())) {
            throw new EmailAlreadyExistsException("This email address is already taken.");
        }

        // Business Verification Rule 2: Advanced logical check (e.g., regional restriction)
        if (dto.getAge() < 21 && "US".equals(getUserRegion())) {
            throw new UnderageException("Users in the US region must be at least 21.");
        }

        // Save entity to database after successful verification
    }
    
    private String getUserRegion() {
        return "US"; // Mock helper
    }
}
```