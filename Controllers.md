The following entries show the function of the controllers used in this project

maybe with mermaid

### AccountController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/AccountController.kt">Jump to code</a>)

path:"/v1/account/request-password-change/{email}"

![pass change request](https://github.com/amplimindcc/backend/assets/164369282/7777b9e8-d448-4924-943d-a40936c684fa)

path:"/v1/account/change-password"

![passchange](https://github.com/amplimindcc/backend/assets/164369282/a2a4219c-5a09-4184-80ce-4125e4eb202b)


### AdminController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/AdminController.kt">Jump to code</a>)

todo


### AuthController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/AuthController.kt">Jump to code</a>)

todo

### ProjectController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/ProjectController.kt">Jump to code</a>)

todo

### SubmissionController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/SubmissionController.kt">Jump to code</a>)

todo


### UserController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/UserController.kt">Jump to code</a>)

path:v1/user

```mermaid
sequenceDiagram
    participant User
    participant UserController
    participant UserService
    participant UserUtils
    participant UserRepository
    User->>UserController: requestIsAdmin()
    activate UserController
    UserController->>UserService: requestIsAdmin()
    activate UserService
    UserService->>UserUtils: fetchLoggedInUser()
    UserUtils-->>UserService: User
    UserService->>UserService: fetchUserInfosForEmail(email<String>)
    activate UserService
    UserService->>UserRepository: findByEmail(email<String>)
    UserRepository-->>UserService: UserDetails
    UserService-->>UserService:UserInfoResponseDTO
    deactivate UserService
    UserService-->>UserController: IsAdminResponseDTO
    deactivate UserService
    UserController-->>User:IsAdminResponseDTO
    deactivate UserController
```
 
### GlobalExceptionHandler(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/exceptionhandler/GlobalExceptionHandler.kt">Jump to code</a>)

todo
