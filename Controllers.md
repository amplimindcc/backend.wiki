The following entries show the function of the controllers used in this project


### AccountController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/AccountController.kt">Jump to code</a>)

path:"/v1/account/request-password-change/{email}"

```mermaid
sequenceDiagram
    actor User
    participant AccountController
    participant UserService
    participant ValidationUtils
    participant UserRepository
    participant JWTUtils
    participant EmailService
    User->>AccountController:requestPasswordReset(email<String>)
    activate AccountController
    AccountController->>UserService:requestPasswordReset(email<String>)
    activate UserService
    UserService->>ValidationUtils:validateEmail(email<String>)
    activate ValidationUtils
    ValidationUtils-->>UserService: 
    deactivate ValidationUtils
    UserService->>UserRepository:findByEmail(email<String>)
    activate UserRepository
    UserRepository-->>UserService: User
    deactivate UserRepository
    UserService->>JWTUtils: createToken(..)
    activate JWTUtils
    JWTUtils-->>UserService: token<String>
    deactivate JWTUtils
    UserService->>EmailService:sendEmail(email<String>,mailSubject<String>,mailBody<String)
    activate EmailService
    EmailService-->>UserService: 
    deactivate EmailService
    UserService-->>AccountController: 
    deactivate UserService
    AccountController-->>User: ok
    deactivate AccountController
```

path:"/v1/account/change-password"

```mermaid
sequenceDiagram
    actor U as User
    participant A as AccountController
    participant US as UserService
    participant R as RequestPasswordTokenStorage
    participant J as JWTUtils
    participant V as ValidationUtils
    participant UR as UserRepository
    link US: Wiki @ https://github.com/amplimindcc/backend/wiki/Services#userservicejump-to-code
    U->>A: changePassword(changePasswordRequestDTO)
    activate A
    A->>US: changePassword(changePasswordRequestDTO)
    activate US
    US->>R: isTokenUsed(token<String>)
    activate R
    R-->>US: 
    deactivate R
    US->>J: getClaimItem(token<String>,JWTUtils.mailkey<String>)
    activate J 
    J-->>US: email<String>
    deactivate J 
    US->>V:validatePassword(password<String>)
    activate V 
    V-->>US: 
    deactivate V 
    US->>V:validateEmail(email<String>)
    activate V 
    V-->>US: 
    deactivate V 
    US->>UR: findByEmail(email<String>)
    activate UR 
    UR-->>US: User
    deactivate UR
    US->>UR:save(User)
    activate UR
    UR-->>US: 
    deactivate UR
    US->>R: addToken(token<String>)
    activate R 
    R-->>US: 
    deactivate R 
    US-->>A: 
    A-->>U: ok
```

### AdminController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/AdminController.kt">Jump to code</a>)

todo


### AuthController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/AuthController.kt">Jump to code</a>)

todo

### ProjectController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/ProjectController.kt">Jump to code</a>)

path:v1/project/fetch

```mermaid
sequenceDiagram
    actor U as User
    participant P as ProjectController
    participant UU as UserUtils
    participant S as SubmissionService
    participant SR as SubmissionRepository
    participant PS as ProjectService
    participant PR as ProjectRepository

    U->>P:getUserProject()
    activate P 
    critical Get logged in User
    P->>UU:fetchLoggedInUser()
    activate UU 
    option No authentication
    UU-->>U: NoAuthenticationException 
    option has authentication
    UU-->>P:UserDetails
    deactivate UU
    end
    P->>S:setExpirationIfNotSet(email<String>)
    activate S
    critical Try to get Submission via email
    S->>SR:findByUserEmail(email)
    activate SR 
    option fail
    SR-->>S:null
    S-->>U:ResourceNotFoundException
    option success
    SR-->>S:Submission
    deactivate SR
    end
    opt submission epiration date == null
    S->>SR:save(submission)
    activate SR 
    SR-->>S: 
    deactivate SR 
    end
    S-->>P: 
    deactivate S
    P->>S:getProjectIdOfUser(email<String>)
    activate S 
    critical Try find submission via email
    S->>SR: findByUserEmail(email<String>)
    activate SR
    option fail
    SR-->>S:null
    S-->>U:ResourceNotFoundException
    option success
    SR-->>S:Submission
    deactivate SR
    end
    S-->>P:projectID<Long>
    deactivate S 
    P->>PS: fetchProjectById(projectID<Long>)
    activate PS 
    critical Look if Project with ID exists
    PS->>PR:findById(ID<Long>)
    activate PR 
    option fail
    PR-->>PS:nothing
    PS-->>U:ResourceNotFoundException
    option success
    PR-->>PS: Project
    deactivate PR
    end
    PS-->>P:UserProjectResponseDTO
    deactivate PS
    P-->>U:UserProjectResponseDTO
    deactivate P 

```

### SubmissionController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/SubmissionController.kt">Jump to code</a>)

todo


### UserController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/UserController.kt">Jump to code</a>)

path:v1/user

```mermaid
sequenceDiagram
    Actor User
    participant UserController
    participant UserService
    participant UserUtils
    participant UserRepository
    User->>UserController: requestIsAdmin()
    activate UserController
    UserController->>UserService: requestIsAdmin()
    activate UserService
    UserService->>UserUtils: fetchLoggedInUser()
    activate UserUtils
    UserUtils-->>UserService: User
    deactivate UserUtils
    UserService->>UserService: fetchUserInfosForEmail(email<String>)
    activate UserService
    UserService->>UserRepository: findByEmail(email<String>)
    activate UserRepository
    UserRepository-->>UserService: UserDetails
    deactivate UserRepository
    UserService-->>UserService:UserInfoResponseDTO
    deactivate UserService
    UserService-->>UserController: IsAdminResponseDTO
    deactivate UserService
    UserController-->>User:IsAdminResponseDTO
    deactivate UserController
```
 
### GlobalExceptionHandler(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/exceptionhandler/GlobalExceptionHandler.kt">Jump to code</a>)

todo

***
Diagrams made with Mermaid