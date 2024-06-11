The following entries show the function of the controllers used in this project


### AccountController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/AccountController.kt">Jump to code</a>)
<details><summary>
path: "/v1/account/request-password-change/{email}"
</summary>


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
</details>
<details><summary>
path: "/v1/account/change-password"
</summary>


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
</details>

### AdminController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/AdminController.kt">Jump to code</a>)


<details><summary>
path: "/v1/admin/project/add"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant PS as ProjectService
    participant PR as ProjectRepository

    U->>AC: addProject(CreateProjectRequestDTO)
    activate AC
    AC->>PS: addProject(CreateProjectRequestDTO)
    activate PS
    PS->>PR: save(Project)
    activate PR
    PR-->>PS: 
    deactivate PR
    PS-->>AC: 
    deactivate PS
    AC-->>U: 
    deactivate AC
```
</details>

<details><summary>
path: "/v1/admin/project/fetch/all"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant PS as ProjectService
    participant PR as ProjectRepository

    U->>AC: fetchAllProjects()
    activate AC
    AC->>PS: fetchAllProjects()
    activate PS
    PS->>PR: findAll()
    activate PR
    PR-->>PS: List<Project>
    deactivate PR
    PS-->>AC: List<Project>
    deactivate PS
    AC-->>U: List<Project>
    deactivate AC
```
</details>

<details><summary>
path: "/v1/admin/fetch/users/all"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant US as UserService
    participant UR as UserRepository

    U->>AC: fetchAllUsers()
    activate AC
    AC->>US: fetchAllUserInfos()
    activate US
    US->>UR: findAll()
    activate UR
    UR-->>US: List<User>
    deactivate UR
    US-->>AC: List<FullUserInfoResponseDTO>
    deactivate US
    AC-->>U: List<FullUserInfoResponseDTO>
```
</details>
<details><summary>
path: "/v1/admin/fetch/user/{email}"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant VU as ValidationUtils
    participant US as UserService
    participant UR as UserRepository

    U->>AC: fetchUserInfosForEmail(email<String>)
    activate AC
    AC->>VU: validateEmail(email)
    activate VU
    VU-->>AC: 
    deactivate VU  
    AC->>US: fetchUserInfosForEmail(email<String>)
    activate US
    US->>UR: findByEmail(email<Sting>)
    activate UR
    UR-->>US: User
    deactivate UR
    US-->>AC: UserInfoResponseDTO
    deactivate US
    AC-->>U: UserInfoResponseDTO
    deactivate AC
```
</details>
<details><summary>
path: "/v1/admin/user/{email}"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant VU as ValidationUtils
    participant US as UserService
    participant SR as SubmissionRepository
    participant UR as UserRepository
    participant ITES as InviteTokenExpirationService
    participant ITER as InviteTokenExpirationRepository

    U->>AC: deleteUserByEmail(email<String>)
    activate AC
    AC->>VU: validateEmail(email<String>)
    activate VU
    VU-->>AC: 
    deactivate VU
    AC->>US: deleteUserByEmail(email<String>)
    activate US
    US->>SR: findByUserEmail(email<String>)
    activate SR
    SR-->>US: Submission
    deactivate SR
    opt Submission != null
    US->>SR: delete(Submission)
    activate SR
    SR-->>US: 
    deactivate SR
    end
    US->>UR: findByEmail(email<String>)
    activate UR
    UR-->>US: User
    deactivate UR
    US->>UR: delete(User)
    activate UR
    UR-->>US: 
    deactivate UR
    US->>ITES: deleteEntryForUser(email<String>)
    activate ITES
    ITES->>ITER: deleteByEmail(email<String>)
    activate ITER
    ITER-->>ITES: 
    deactivate ITER
    ITES-->>US: 
    deactivate ITES
    US-->>AC: DeletedUserInfoResponseDTO
    deactivate US
    AC-->>U: DeletedUserInfoResponseDTO
    deactivate AC
```
</details>
<details><summary>
path: "/v1/admin/invite"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant VU as ValidationUtils
    participant US as UserService
    participant JWTU as JWTUtils
    participant ITES as InviteTokenExpirationService
    participant ITER as InviteTokenExpirationRepository
    participant ES as EmailService

    U->>AC: createInvite(InviteRequestDTO)
    activate AC
    AC->>VU: validateEmail(email<String>)
    activate VU
    VU-->>AC: 
    deactivate VU
    AC->>US: handleInvite(InviteRequestDTO)
    activate US
    US->>US: sendInviteText(InviteRequestDTO,expirationTime<Long>)
    activate US
    US->>JWTU: createTokens(Map<String,Any>, expiration<Date>)
    activate JWTU
    JWTU-->>US: Token<String>
    deactivate JWTU
    US->>US: fetchInviteSubject(isAdmin<boolean>)
    activate US
    US-->>US: subject<String>
    deactivate US
    US->>US: fetchInviteText(token, isAdmin<Boolean>, expirationTime<Long>)
    activate US
    US-->>US: Text<String>
    deactivate US
    US->>ITES: updateExpirationToken(email<String>, expiration<Long>)
    activate ITES
    ITES->>ITER: findByEmail(email<String>)
    activate ITER
    ITER-->>ITES: InviteTokenExpiration?
    deactivate ITER
    opt If email doesn't have associated token expiration
    ITES->>ITER: save(InviteTokenExpiration)
    activate ITER
    ITER-->>ITES: 
    deactivate ITER
    end
    ITES->>ITER: save(InviteTokenExpiration)
    activate ITER
    ITER-->>ITES: 
    deactivate ITER
    ITES-->>US: 
    deactivate ITES
    US->>ES: sendEmail(email<String>,subject<String>,text<String>)
    activate ES
    ES-->>US: 
    deactivate ES
    US-->>US: 
    deactivate US
    US->>US: fetchExpirationDate(email<String>)
    activate US
    US->>ITES:fetchExpirationDateForUser(email<String)
    activate ITES
    ITES->>ITER: findByEmail(email<String>)
    activate ITER
    ITER-->>ITES: InviteTokenExpiration
    deactivate ITER
    ITES-->>US: expirationDate<String>
    deactivate ITES
    US-->>US: expirationDate<String>
    deactivate US
    US-->>AC: FullUserInfoResponseDTO
    deactivate US
    AC-->>U: FullUserInfoResponseDTO
```

</details>
<details><summary>
path: "/v1/admin/change/submissionstate/reviewed/{email}"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant VU as ValidationUtils
    participant S as SubmissionService
    participant SR as SubmissionRepository
    participant EP as EventPublisher

    U->>AC: changeSubmissionStateReviewed(email<String>)
    activate AC
    AC->>VU: validateEmail(email<String>)
    activate VU
    VU-->>AC: 
    deactivate VU
    AC->>S: changeSubmissionStateReviewed(email<String>)
    activate S 
    S->>SR: findByUserEmail(email<String>)
    activate SR
    SR-->>S: Submission
    deactivate SR 
    S->>SR: save(Submission)
    activate SR
    SR-->>S: 
    deactivate SR
    S->>EP: publishEvent(SubmissionStatusChangedEvent)
    activate EP
    EP-->>S: 
    deactivate EP
    S-->>AC: SubmissionInfoResponseDTO
    deactivate S
    AC-->U: SubmissionInfoResponseDTO
    deactivate AC
```
</details>
<details><summary>
path: "/v1/admin/change/project/active"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant PS as ProjectService
    participant PR as ProjectRepository

    U->>AC: changeProjectActive(ChangeProjectActiveStatusRequestDTO)
    activate AC
    AC->>PS: changeProjectActive(changeProjectActiveStatusRequestDTO)
    activate PS
    PS->>PR: findById(projectID<Long>)
    activate PR
    PR-->>PS: Project
    deactivate PR
    PS->>PR: save(Project)
    activate PR
    PR-->>PS: Project
    deactivate PR
    PS-->>AC: Project
    deactivate PS
    AC-->>U: Project
```
</details>

<details><summary>
path: "/v1/admin/change/project/title"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant PS as ProjectService
    participant PR as ProjectRepository

    U->>AC: changeProjectTitle(changeProjectTitleRequestDTO)
    activate AC
    AC->>PS: changeProjectTitle(changeProjectTitleRequestDTO)
    activate PS
    PS->>PR: findById(projectID<Long>)
    activate PR
    PR-->>PS: Project
    deactivate PR
    PS->>PR: save(Project)
    activate PR
    PR-->>PS: Project
    deactivate PR
    PS-->>AC: Project
    deactivate PS
    AC-->>U: Project
```
</details>
<details><summary>
path: "/v1/admin/fetch/project/{email}"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant VU as ValidationUtils
    participant S as SubmissionService
    participant SR as SubmissionRepository
    participant PS as ProjectService
    participant PR as ProjectRepository


    U->>AC: getUserProject(email<String>)
    activate AC
    AC->>VU: validateEmail(email<String>)
    activate VU
    VU-->>AC: 
    deactivate VU
    AC->>S: getProjectIdOfUser(email<String>)
    activate S
    S->>SR: findByUserEmail(email<String>)
    activate SR
    SR-->>S: Submission
    deactivate SR
    S-->>AC: projectID<Long>
    deactivate S
    AC->>PS: fetchProjectById(projectId<Long>)
    activate PS
    PS->>PR: findById(id<Long>)
    activate PR
    PR-->>PS: Project
    deactivate PR
    PS-->>AC: UserProjectResponseDTO
    deactivate PS
    AC-->>U: UserProjectResponseDTO
    deactivate AC
```
</details>

<details><summary>
path: "/v1/admin/fetch/repo/url/{email}"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant SR as SubmissionRepository

    U->>AC: getUserLink(email<String>)
    activate AC
    AC->>SR: findByUserEmail(email<String>)
    activate SR
    SR-->>AC: Submission
    deactivate SR
    AC-->>U: link<String>
    deactivate AC
```
</details>

<details><summary>
path: "/v1/admin/project/{projectId}"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant PS as ProjectService
    participant PR as ProjectRepository
    participant SR as SubmissionRepository

    U->>AC: deleteProject(projectId<Long>)
    activate AC
    AC->>PS: deleteProject(projectId<Long>)
    activate PS
    PS->>PR: findById(id<Long>)
    activate PR
    PR-->>PS: 
    deactivate PR
    PS->>SR: findByProjectId(id<Long>)
    activate SR
    SR-->>PS: List<Submission>
    deactivate SR
    PS->>PR: deleteById(id<Long>)
    activate PR
    PR-->>PS: 
    deactivate PR
    PS-->>AC: 
    deactivate PS
    AC-->>U: 
    deactivate AC
```
</details>

<details><summary>
path: "/v1/admin/resend/invite"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant VU as ValidationUtils
    participant US as UserService
    participant UR as UserRepository
    participant JWTU as JWTUtils
    participant ITES as InviteTokenExpirationService
    participant ITER as InviteTokenExpirationRepository
    participant ES as EmailService

    U->>AC: resendInvite(InviteRequestDTO)
    activate AC
    AC->>VU: validateEmail(email<String>)
    activate VU
    VU-->>AC: 
    deactivate VU
    AC->>US: handleResendInvite(InviteRequestDTO)
    activate US
    US->>UR: findByEmail(email<String>)
    activate UR
    UR-->>US: User
    deactivate UR
    US->>US: sendInviteText(InviteRequestDTO,expirationTime<Long>)
    activate US
    US->>JWTU: createTokens(Map<String,Any>, expiration<Date>)
    activate JWTU
    JWTU-->>US: Token<String>
    deactivate JWTU
    US->>US: fetchInviteSubject(isAdmin<boolean>)
    activate US
    US-->>US: subject<String>
    deactivate US
    US->>US: fetchInviteText(token, isAdmin<Boolean>, expirationTime<Long>)
    activate US
    US-->>US: Text<String>
    deactivate US
    US->>ITES: updateExpirationToken(email<String>, expiration<Long>)
    activate ITES
    ITES->>ITER: findByEmail(email<String>)
    activate ITER
    ITER-->>ITES: InviteTokenExpiration?
    deactivate ITER
    opt If email doesn't have associated token expiration
    ITES->>ITER: save(InviteTokenExpiration)
    activate ITER
    ITER-->>ITES: 
    deactivate ITER
    end
    ITES->>ITER: save(InviteTokenExpiration)
    activate ITER
    ITER-->>ITES: 
    deactivate ITER
    ITES-->>US: 
    deactivate ITES
    US->>ES: sendEmail(email<String>,subject<String>,text<String>)
    activate ES
    ES-->>US: 
    deactivate ES
    US-->>US: 
    deactivate US
    US->>US: fetchExpirationDate(email<String>)
    activate US
    US->>ITES:fetchExpirationDateForUser(email<String)
    activate ITES
    ITES->>ITER: findByEmail(email<String>)
    activate ITER
    ITER-->>ITES: InviteTokenExpiration
    deactivate ITER
    ITES-->>US: expirationDate<String>
    deactivate ITES
    US-->>US: expirationDate<String>
    deactivate US
    US-->>AC: FullUserInfoResponseDTO
    deactivate US
    AC-->>U: FullUserInfoResponseDTOP
    deactivate AC
```
</details>

<details><summary>
path: "/v1/admin/invite/expiration/{email}"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant ITES as InviteTokenExpirationService
    participant ITER as InviteTokenExpirationRepository

    U->>AC: fetchExpirationForInvite(email<String>)
    activate AC
    AC->>ITES: fetchExpirationDateForUser(email<String>)
    activate ITES
    ITES->>ITER: findByEmail(email<String>)
    activate ITER
    ITER-->>ITES: InviteTokenExpiration
    deactivate ITER
    ITES-->>AC: expirationDate<String>
    deactivate ITES
    AC-->>U: expirationDate<String>
    deactivate AC
```
</details>
<details><summary>
path: "/v1/admin/submission/all"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant S as SubmissionService
    participant SR as SubmissionRepository

    U->>AC: fetchAllSubmissions()
    activate AC
    AC->>S: fetchAllSubmissions()
    activate S 
    S->>SR: findAll()
    activate SR
    SR-->>S: List<Submission
    deactivate SR
    S-->>AC: List<SubmissionInfoResponseDTO>
    deactivate S
    AC-->U: List<SubmissionInfoResponseDTO>
```
</details>
<details><summary>
path: "/v1/admin/submission/status/subscribe"
</summary>

```mermaid
sequenceDiagram
    actor U as User
    participant AC as AdminController
    participant SCL as SubmissionStatusChangedListener

    U->>AC: subscribeToSubmissionStatus()
    activate AC
    AC->>SCL: addEmitter(emitter<SseEmitter>)
    activate SCL
    SCL-->AC: emitter<SseEmitter>
    deactivate SCL
    AC-->>U: emitter<SseEmitter>
    deactivate AC
```
</details>

### AuthController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/AuthController.kt">Jump to code</a>)

<details><summary>
path: "/v1/auth/login"
</summary>


```mermaid
sequenceDiagram
    actor U as User
    participant AuC as AuthController
    participant AuP as AuthenticationProvider
    participant RA as RateLimitAspect

    U->>AuC: login(LoginRequestDTO)
    activate AuC
    AuC->>AuP: authenticate()
    activate AuP
    AuP-->>AuC: Authentication
    deactivate AuP
    AuC->>RA: resetCount()
    activate RA
    RA-->>AuC: 
    deactivate RA
    AuC-->>U: 
    deactivate AuC
```
</details>

<details><summary>
path: "/v1/auth/register"
</summary>


```mermaid
sequenceDiagram
    actor U as User
    participant AuC as AuthController
    participant US as UserService
    participant J as JWTUtils
    participant UR as UserRepository
    participant IES as InviteTokenExpirationService
    participant IER as InviteTokenExpirationRepository
    participant AP as AuthenticationProvider

    U->>AuC: invite(RegisterRequestDTO, HttpSession)
    activate AuC
    AuC->>US: handleRegister(RegisterRequestDTO, HttpSession)
    activate US 
    US->>J: getClaimItem(token<String>, MAIL_KEY<String>)
    activate J 
    J-->> US: String
    deactivate J
    US->>J: getClaimItem(token<String>, ADMIN_KEY<String>)
    activate J 
    J-->> US: Boolean
    deactivate J
    US->>UR: findByEmail(email<String>)
    activate UR
    UR-->>US: User
    deactivate UR
    US->>IES: deleteEntryForUser(email<String>)
    activate IES
    IES->>IER: deleteByEmail(email<String>)
    activate IER
    IER-->>IES: 
    deactivate IER
    IES-->>US: 
    deactivate IES
    US->>AP: authenticate(UsernamePasswordAuthenticationToken)
    activate AP
    AP-->>US:Authentication
    deactivate AP
    US-->>AuC: 
    deactivate US
    AuC-->>U: 
    deactivate AuC
```
</details>

<details><summary>
path: "/v1/auth/check-login"
</summary>


```mermaid
sequenceDiagram
    actor U as User
    participant AuC as AuthController
    participant SCH as SecurityContextHolder


    U->>AuC: checkLogin()
    activate AuC
    loop Twice
        AuC->>SCH: SecurityContextHolder.getContext()
        activate SCH
        SCH-->>AuC: Context
    end
    opt isAuthenticated
        AuC->>SCH: SecurityContextHolder.getContext()
        activate SCH
        SCH-->>AuC: Context
        deactivate SCH
        AuC-->>U: UserEmailResponseResponseDTO
    end
    
    AuC-->>U: HttpStatus.UNAUTHORIZED
    deactivate AuC
```
</details>

<details><summary>
path. "/v1/auth/check-token/{token}"
</summary>


```mermaid
sequenceDiagram
    actor U as User
    participant AuC as AuthController
    participant J as JWTUtils

    U->>AuC: checkTokenValidity(token<String>)
    activate AuC
    AuC->>J: validateToken(token<String>)
    activate J
    J-->>AuC: 
    deactivate J
    AuC-->>U: String
    deactivate AuC
```
</details>

### ProjectController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/ProjectController.kt">Jump to code</a>)

<details><summary>
path: "/v1/project/fetch"
</summary>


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
    P->>UU:fetchLoggedInUser()
    activate UU 
    UU-->>P:UserDetails
    deactivate UU
    P->>S:setExpirationIfNotSet(email<String>)
    activate S
    S->>SR:findByUserEmail(email)
    activate SR 
    SR-->>S:Submission
    deactivate SR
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
    S->>SR: findByUserEmail(email<String>)
    activate SR
    SR-->>S:Submission
    deactivate SR
    S-->>P:projectID<Long>
    deactivate S 
    P->>PS: fetchProjectById(projectID<Long>)
    activate PS 
    PS->>PR:findById(ID<Long>)
    activate PR
    PR-->>PS: Project
    deactivate PR
    PS-->>P:UserProjectResponseDTO
    deactivate PS
    P-->>U:UserProjectResponseDTO
    deactivate P 

```
</details>

### SubmissionController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/SubmissionController.kt">Jump to code</a>)

<details><summary>
path: "/v1/submission/submit"
</summary>


```mermaid
sequenceDiagram
    actor U as User
    participant SC as SubmissionController
    participant S as SubmissionService
    participant UU as UserUtils
    participant SR as SubmissionRepository
    participant GS as GithubService
    participant GAPI as GithupAPIClient
    participant EP as EventPublisher

    U->>SC: submit(SubmitSolutionRequestDTO)
    activate SC
    SC->>S: submitCode(SubmitSolutionRequestDTO)
    activate S
    S->UU: fetchLoggedInUser()
    activate UU
    UU-->>S: UserDetails
    deactivate UU 
    S->>SR: findUserByEmail(userEmail<String>)
    activate SR
    SR-->>S: Submission
    deactivate SR
    S->>GS: submitGitRepositoryExists(reponame<String>)
    activate GS
    GS->>GAPI: getSubmissionRepository(repoName)
    activate GAPI
    GAPI-->>GS: Boolean
    deactivate GAPI
    GS-->>S: Boolean
    deactivate GS
    S->>GS: createRepo(email<String>)
    activate GS
    GS->>GAPI: createSubmissionRepository(organisation<string>, submissionRepository)
    activate GAPI
    GAPI-->>GS: CreateRepoResponse
    deactivate GAPI
    GS->>S: CreateRepoResponse
    deactivate GS
    S->>GS: pushToRepo(submitSolutionRequestDTO, userEmail)
    activate GS
    GS-->>S: 
    deactivate GS
    S->>GS: triggerLintingWorkFlow(reponame<String>)
    activate GS
    GS->>GAPI: triggerWorkflow(repoName, workflowName, workflowDispatch)
    activate GAPI
    GAPI-->>GS: 
    deactivate GAPI
    GS-->>S: 
    deactivate GS
    S->>SR: save(submission)
    activate SR
    SR-->>S: 
    deactivate SR
    S->>EP:publishEvent(SubmissionStatusChangedEvent(submission))
    activate EP
    EP-->>S: 
    deactivate EP
    S-->>SC:SubmissionInfoResponseDTO
    deactivate S
    SC-->>U: SubmissionInfoResponseDTO
    deactivate SC
```
</details>

<details><summary>
path: "/v1/submission/lint/{email}"
</summary>


```mermaid
sequenceDiagram
    actor U as User
    participant SC as SubmissionController
    participant S as SubmissionService
    participant GH as GitHubService
    participant GAPI as GitHubApiClient
    participant Z as ZipUtils

    U->>SC:getLinterResults(email<String>)
    activate SC
    SC->>S: getLinterResponse(email<String>)
    activate S
    S->>GH: getLintingResult(email<String>)
    activate GH
    GH->>GAPI: getArtifacts(reponame<String>)
    activate GAPI
    GAPI-->>GH: ArtifactsResponse
    deactivate GAPI
    GH->>GAPI: downloadArtifact(reponame<string>, id<Int>)
    activate GAPI
    GAPI-->>GH: Artifact
    deactivate GAPI
    GH->>Z: openZipFile(byteStream)
    activate Z
    Z-->>GH: ZipInputStream
    deactivate Z
    GH->>Z: readLintResult(ZipInputStream)
    activate Z 
    Z-->>GH: String
    deactivate Z
    GH-->>S: LintResultResponseDTO
    deactivate GH
    S-->>SC: LintResultResponseDTO
    deactivate S 
    SC-->>U: LintResultResponseDTO
    deactivate SC
```
</details>

<details><summary>
path: "/v1/submission/active"
</summary>


```mermaid
sequenceDiagram
    actor U as User
    participant SC as SubmissionController
    participant S as SubmissionService
    participant UU as UserUtils
    participant SR as SubmissionRepository

    U->>SC: fetchSubmissionActiveInfo()
    activate SC
    SC->>S: fetchSubmissionActiveInfo()
    activate S
    S->>UU: fetchLoggedInUser()
    activate UU
    UU-->>S: UserDetails
    deactivate UU
    S->>SR: findByUserEmail(email<String>)
    activate SR
    SR-->>S: Submission
    deactivate SR
    S-->>SC: SubmissionActiveInfoDTO
    deactivate S
    SC-->>U: SubmissionActiveInfoDTO
    deactivate SC
    
```
</details>

### UserController(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/UserController.kt">Jump to code</a>)

<details><summary>
path: "/v1/user/check-admin"
</summary>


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
</details>

### GlobalExceptionHandler(<a href="https://github.com/amplimindcc/backend/blob/main/src/main/kotlin/de/amplimind/codingchallenge/controller/exceptionhandler/GlobalExceptionHandler.kt">Jump to code</a>)

todo

***
Diagrams made with Mermaid