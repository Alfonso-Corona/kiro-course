# Users API — Technical Design Document

Source inputs:
- OpenAPI contract: `user-api.yaml` (User Management API v1.0.0)
- Requirements: `.kiro/specs/users-api/requirements.md`

Stack (fixed by the task): AWS Lambda (Java 21), AWS SAM, Amazon API Gateway HTTP API, Amazon Cognito User Pool with an API Gateway JWT authorizer, Maven. Cognito is the only system of record; there is no DynamoDB, RDS, or any other persistent store anywhere in this design.

---

## 0. Overview

The API exposes four operations over a single `User` resource. All user state lives in one Cognito User Pool. API Gateway validates JWTs for the three protected routes and rejects unauthenticated traffic before Lambda is invoked; the public `POST /users` route bypasses the authorizer. Each Lambda invocation calls the service layer, which calls the repository layer, which calls Cognito admin APIs with the AWS SDK for Java v2. Responses are mapped back to the shapes and status codes defined in the OpenAPI spec.

### Endpoints

| Operation | Route | Auth | Success | Error codes (status) |
|---|---|---|---|---|
| createUser | `POST /users` | Public (`security: []`) | 201 + `Location` header | `VALIDATION_ERROR` (400), `EMAIL_ALREADY_EXISTS` (409) |
| getUserById | `GET /users/{id}` | JWT | 200 | `VALIDATION_ERROR` (400), `UNAUTHORIZED` (401, from API Gateway), `USER_NOT_FOUND` (404) |
| updateUser | `PUT /users/{id}` | JWT | 200 | `VALIDATION_ERROR` (400), `UNAUTHORIZED` (401), `USER_NOT_FOUND` (404), `EMAIL_ALREADY_EXISTS` (409) |
| deleteUser | `DELETE /users/{id}` | JWT | 204, empty body | `VALIDATION_ERROR` (400), `UNAUTHORIZED` (401), `USER_NOT_FOUND` (404) |

Every 4xx response carries a JSON `Error` body (`code`, `message`, optional `details[]` of `{field, message}`) with `Content-Type: application/json`. The `password` field is write-only: it is accepted on create, passed once to Cognito, and never appears in any response, log, or metric.

### Runtime interaction

1. Client calls the HTTP API endpoint.
2. For `GET/PUT/DELETE /users/{id}`, the JWT authorizer validates the `Authorization: Bearer <token>` header against the User Pool issuer and client audience. Missing/expired/foreign tokens get 401 and no Lambda invocation. `POST /users` is not bound to the authorizer.
3. API Gateway proxies the request (payload format 2.0) to the Lambda function dedicated to that route.
4. The handler parses and validates the event/body, calls the service, and translates domain results and exceptions into an `APIGatewayV2HTTPResponse` with the status code, headers (`Location` on 201, `Content-Type` elsewhere), and JSON body defined by the spec.

---

## 1. Project structure

One Maven project produces one deployable artifact containing four Lambda handlers; SAM wires each handler class to its own `AWS::Serverless::Function` resource. This keeps the artifact small (good for cold starts) while satisfying one-function-per-operation at the infrastructure level.

```
users-api/
├── template.yaml                 # SAM template (infra + routes + authorizer + Cognito pool)
├── pom.xml                       # Maven build; aws-lambda-java-core/events, SDK v2 cognitoidentityprovider, Jackson, JUnit5, Mockito
├── user-api.yaml                 # copy of the contract, used by contract tests
├── scripts/
│   └── smoke-tests.sh            # deployed-environment integration tests
├── edge/
│   └── template.yaml             # us-east-1 stack: Lambda@Edge 401 body-rewrite function
└── src/
    ├── main/java/com/example/usersapi/
    │   ├── handler/              # One class per endpoint; API Gateway event -> HTTP response
    │   │   ├── CreateUserHandler.java
    │   │   ├── GetUserHandler.java
    │   │   ├── UpdateUserHandler.java
    │   │   └── DeleteUserHandler.java
    │   ├── service/              # Business rules; no AWS SDK types cross this boundary
    │   │   ├── UserService.java          # interface
    │   │   └── UserServiceImpl.java
    │   ├── repository/           # All Cognito interaction lives here
    │   │   ├── UserRepository.java       # interface (domain types only)
    │   │   └── CognitoUserRepository.java
    │   ├── model/                # API contract models (mirror the OpenAPI schemas exactly)
    │   │   ├── User.java
    │   │   ├── CreateUserRequest.java
    │   │   ├── UpdateUserRequest.java
    │   │   ├── ErrorResponse.java
    │   │   ├── ErrorDetail.java
    │   │   └── ErrorCode.java            # VALIDATION_ERROR, UNAUTHORIZED, USER_NOT_FOUND, EMAIL_ALREADY_EXISTS, INTERNAL_ERROR
    │   ├── exception/
    │   │   ├── ApiException.java         # base: carries ErrorCode + HTTP status
    │   │   ├── ValidationException.java # carries List<ErrorDetail>
    │   │   ├── EmailConflictException.java
    │   │   ├── UserNotFoundException.java
    │   │   ├── UnauthorizedException.java
    │   │   └── InternalErrorException.java
    │   ├── validator/
    │   │   ├── CreateUserRequestValidator.java
    │   │   ├── UpdateUserRequestValidator.java
    │   │   └── UuidValidator.java       # path parameter {id} format check
    │   ├── config/
    │   │   └── AppConfig.java           # lazily-initialized static singleton: CognitoClient, ObjectMapper, validators/services/repos
    │   └── util/
    │       ├── Json.java                # strict ObjectMapper helpers (unknown-field capture)
    │       └── DateTimeUtil.java        # Instants <-> RFC 3339 strings with timezone
    └── test/java/com/example/usersapi/
        ├── handler/ ...                 # per-handler unit tests
        ├── service/ ...                  # service unit tests with mocked repository
        ├── repository/ ...               # repository unit tests with mocked CognitoClient
        └── validator/ ...                # rule-by-rule validation tests
```

Package responsibilities:

- **handler** — one class per operation implementing `RequestHandler<APIGatewayV2HTTPEvent, APIGatewayV2HTTPResponse>` (aws-lambda-java-events, payload format 2.0). Owns event parsing, path/body validation calls, and exception-to-response translation. Contains no business logic.
- **service** — `UserService` with `createUser`, `getUserById`, `updateUser`, `deleteUser`. Enforces cross-layer business rules (conflict detection, update orchestration) and translates repository exceptions into domain exceptions.
- **repository** — `UserRepository` interface implemented by `CognitoUserRepository`, the only place in the codebase that touches `software.amazon.awssdk.services.cognitoidentityprovider`. Maps Cognito attributes to/from domain models and converts SDK exceptions.
- **model** — plain records mirroring the OpenAPI schemas (`User`, `CreateUserRequest`, `UpdateUserRequest`, `Error`). Jackson annotations keep the wire format identical to the spec (`additionalProperties: false` enforced by validators, not by silently ignoring fields).
- **exception** — hierarchy described in section 6.
- **validator** — reusable rule checks returning `List<ErrorDetail>` so failures can be aggregated per field (requirement 8.2).
- **config** — `AppConfig` builds and caches the `CognitoClient`, `ObjectMapper`, and the wired service instance once per execution environment (requirement 11.3), reading `USER_POOL_ID` and `USER_POOL_CLIENT_ID` from environment variables.
- **util** — RFC 3339 date formatting and JSON helpers.

---

## 2. SAM template design

### 2.1 Resources overview

- `AWS::Cognito::UserPool` — the identity store and sole system of record.
- `AWS::Cognito::UserPoolClient` — client whose ID forms the JWT authorizer audience and is passed to the functions (requirement 10.5).
- `AWS::Serverless::HttpApi` — HTTP API with inline OpenAPI `DefinitionBody`: routes, JWT authorizer, Lambda integrations, stage.
- Four `AWS::Serverless::Function` resources — `CreateUserFunction`, `GetUserFunction`, `UpdateUserFunction`, `DeleteUserFunction`, runtime `java21`, one handler class each.
- Four `AWS::Lambda::Permission` resources — allow `apigateway.amazonaws.com` to invoke each function for its specific route, scoped to the route ARN.
- `AWS::CloudFront::Distribution` — edge tier in front of the HTTP API whose origin-response Lambda@Edge association conforms authorizer 401 bodies to the contract `Error` schema (section 2.4).
- An auxiliary SAM template `edge/template.yaml`, deployed in us-east-1, defining the Lambda@Edge response-rewrite function referenced by the distribution.

Why this wiring: SAM's shorthand event syntax (`Events: HttpApi:` on a function) is convenient, but per-route authorizer exemption (`POST /users` public, everything else JWT-protected) is clearest and most auditable when expressed directly in the API's OpenAPI document, using the same `security`/`bearerAuth` declarations as `user-api.yaml`. The inline definition keeps routes, authorizer, and integrations in one reviewable place. The alternative (four functions with `HttpApi` events plus a shared `AWS::Serverless::HttpApi` with an `Auth` block) is viable but spreads route authorization semantics across two places; it is not used. The CloudFront edge tier exists solely to conform the authorizer 401 body; keeping the HTTP API (rather than migrating to a REST API, which supports `GatewayResponse` body templates) preserves the fixed HTTP API stack constraint.

### 2.2 Cognito User Pool

```yaml
UsersUserPool:
  Type: AWS::Cognito::UserPool
  Properties:
    UserPoolName: !Sub "${AWS::StackName}-users"
    UsernameAttributes: []            # usernames are opaque strings, not emails
    AliasAttributes: ["email"]        # Cognito enforces email uniqueness -> drives 409
    AutoVerifiedAttributes: ["email"]  # email treated as verified; no verification flow in scope
    UsernameConfiguration: { CaseSensitive: false }
    UsernamePolicy: { MinimumLength: 6, RequireLowercase: false, RequireUppercase: false, RequireNumbers: false, RequireSymbols: false }
    Policies:
      PasswordPolicy: { MinimumLength: 8, RequireLowercase: true, RequireUppercase: true, RequireNumbers: true, RequireSymbols: true, TemporaryPasswordValidityDays: 1 }
    Schema:
      - { Name: email, Required: true, Mutable: true }
      - { Name: given_name, Required: false, Mutable: true }
      - { Name: family_name, Required: false, Mutable: true }

UsersUserPoolClient:
  Type: AWS::Cognito::UserPoolClient
  Properties:
    UserPoolId: !Ref UsersUserPool
    ClientName: users-api
    GenerateSecret: false              # public-style client used to mint test JWTs
    ExplicitAuthFlows: ["ALLOW_USER_SRP_AUTH", "ALLOW_REFRESH_TOKEN_AUTH"]
    PreventUserExistenceErrors: false # we surface our own error semantics
```

Key choices and why:

- **`AliasAttributes: ["email"]`** — the alias mechanism makes Cognito reject a write that would attach an email already claimed by another user (`AliasExistsException`). This is the only reliable server-side uniqueness guarantee Cognito offers, and it directly powers the 409 behavior in requirements 1.4 and 4.5. The service layer also performs a pre-check via `ListUsers` (see section 4) to return the spec-exact error body, with the Cognito exception as the race-condition backstop.
- **`UsernameAttributes: []`** — usernames are opaque (UUIDs). User identity in API responses always comes from the `sub` attribute per requirement 9.2.
- **Password policy** aligned with the contract's 8–16 character rule; the character-class rules exist because Cognito would otherwise reject passwords the API already accepted (assumption, see section 12).
- **No email verification flow**, matching requirement 12.1.

**Confirmed decision (stack-created pool).** The User Pool and its app client are created and owned by this stack; no external-pool parameters exist in the template. Requirement references to a pool ID and client ID resolve exclusively from these resources.

### 2.3 HTTP API, routes, stage

`AWS::Serverless::HttpApi` with `StageName: prod` and an inline `DefinitionBody` that extends `user-api.yaml` with API Gateway-specific extensions. Only the operation-level view is shown here; the document keeps every path, parameter, schema, and response definition byte-for-byte aligned with `user-api.yaml`.

```yaml
UsersHttpApi:
  Type: AWS::Serverless::HttpApi
  Properties:
    StageName: prod
    DefinitionBody:
      openapi: 3.0.3
      info: { title: User Management API, version: 1.0.0 }
      security:
        - bearerAuth: []
      paths:
        /users:
          post:
            security: []                       # public route (spec operation-level override)
            x-amazon-apigateway-integration: *create-integration   # anchors omitted for brevity
        /users/{id}:
          get:    { x-amazon-apigateway-integration: *get-integration }
          put:    { x-amazon-apigateway-integration: *update-integration }
          delete: { x-amazon-apigateway-integration: *delete-integration }
      components:
        securitySchemes:
          bearerAuth:
            type: http
            scheme: bearer
            bearerFormat: JWT
            x-amazon-apigateway-authorizer:
              type: jwt
              identitySource: "$request.header.Authorization"
              jwtConfiguration:
                issuer:
                  - !Sub "https://cognito-idp.${AWS::Region}.amazonaws.com/${UsersUserPool}"
                audience:
                  - !Ref UsersUserPoolClient
      x-amazon-apigateway-cors: {}             # no CORS in scope; placeholder intentionally empty
```

Each integration entry (`create-integration`, etc.) is:

```yaml
type: aws_proxy
httpMethod: POST
payloadFormatVersion: "2.0"
uri: !Sub "${CreateUserFunction.Arn}"          # each route references its own function ARN
```

Route-to-function wiring is therefore explicit and one-to-one: `POST /users` -> `CreateUserFunction`, `GET /users/{id}` -> `GetUserFunction`, `PUT /users/{id}` -> `UpdateUserFunction`, `DELETE /users/{id}` -> `DeleteUserFunction`.

Because the integrations are declared inline rather than generated from SAM `Events`, each function needs an explicit invoke permission scoped to its route:

```yaml
CreateUserFunctionPermission:
  Type: AWS::Lambda::Permission
  Properties:
    FunctionName: !Ref CreateUserFunction
    Action: lambda:InvokeFunction
    Principal: apigateway.amazonaws.com
    SourceArn: !Sub "${UsersHttpApi.ExecutionArn}/POST/users"
# analogous permissions with .../GET/users/*, .../PUT/users/*, .../DELETE/users/*
```

### 2.4 CloudFront edge tier (401 body conformance)

The contract requires 401 bodies to match the `Error` schema (`code: UNAUTHORIZED`, `message: "Missing or invalid JWT bearer token"`). HTTP APIs cannot template authorizer-rejection bodies natively, and switching to a REST API would break the fixed stack constraint, so the design adds an edge tier in front of the HTTP API:

- `AWS::CloudFront::Distribution` with a single origin pointing at the HTTP API endpoint (`Fn::GetAtt UsersHttpApi.ApiEndpoint`), caching disabled (every request forwarded), all methods and headers passed through.
- A Lambda@Edge function with an origin-response trigger: when the origin response status is 401, it replaces the body with the contract `Error` JSON for `UNAUTHORIZED` and sets `Content-Type: application/json`; every other response passes through untouched.
- Lambda@Edge functions must reside in us-east-1, so the rewrite function lives in a small auxiliary SAM template, `edge/template.yaml`, deployed to us-east-1 before the main stack and consumed as a version-qualified function ARN exchanged via a stack output/SSM parameter.

Clients use the distribution domain (exposed as a stack output) as the API's public base URL. The HTTP API endpoint itself remains directly reachable and would return API Gateway's default 401 body; it is treated as an internal/testing surface and recorded as a residual exposure in section 12.

### 2.5 JWT authorizer

- **Type**: `jwt` (HTTP API native authorizer; no custom Lambda authorizer).
- **Identity source**: `$request.header.Authorization`, matching the spec's `Authorization: Bearer <token>`.
- **Issuer**: the User Pool's issuer URL `https://cognito-idp.<region>.amazonaws.com/<userPoolId>`.
- **Audience**: the User Pool client ID. HTTP API JWT authorizers validate `iss`, `exp`, signature, and (when configured) `aud`/`client_id` claims.
- **Application**: global default `security: bearerAuth` at the document level, overridden by `security: []` on `POST /users` only. GET/PUT/DELETE inherit the default and are therefore authorizer-protected. Requirement 7.3 is satisfied by the override; requirements 7.1/7.2 by the inherited default.
- **Claim forwarding**: on authorized routes, the HTTP API includes the validated token's claims in the Lambda event at `requestContext.authorizer.jwt.claims`. The protected handlers read the `sub` claim for ownership enforcement (sections 4 and 8); no token parsing or signature validation happens in Lambda.

### 2.6 Lambda functions

```yaml
CreateUserFunction:
  Type: AWS::Serverless::Function
  Properties:
    FunctionName: !Sub "${AWS::StackName}-create-user"
    CodeUri: .
    Handler: com.example.usersapi.handler.CreateUserHandler::handleRequest
    Runtime: java21
    MemorySize: 1024          # >= 512 MB per requirement 11.2; more memory = faster JVM init
    Timeout: 20               # init must finish well under 10 s (requirement 11.1); headroom for retries
    Environment:
      Variables:
        USER_POOL_ID: !Ref UsersUserPool
        USER_POOL_CLIENT_ID: !Ref UsersUserPoolClient
    Policies: ...            # least-privilege, see below
```

`GetUserFunction`, `UpdateUserFunction`, `DeleteUserFunction` are identical apart from `FunctionName` and `Handler`.

Cold-start posture (requirements 10.4 and 11):

- Static initialization of the SDK client and Jackson mapper in `AppConfig` (11.3).
- `MemorySize: 1024`, `Timeout: 20`.
- No provisioned concurrency by default; the trade-off is documented: the first request on a new execution environment pays JVM + SDK class-loading cost (typically low single-digit seconds with 1 GB, under the 10 s init budget). A `ReservedConcurrency`/provisioned-concurrency setting is deliberately not hard-coded because capacity would idle and cost money at this API's expected traffic; enabling SnapStart (`SnapStart: ApplyOn: PublishedVersions` with versioned functions) is the recommended follow-up if p99 cold-start latency becomes a problem.

### 2.7 IAM roles and policies

Each function gets its own least-privilege policy scoped to the one pool and the Cognito actions that function actually calls.

| Function | Cognito actions allowed |
|---|---|
| CreateUserFunction | `cognito-idp:AdminCreateUser`, `cognito-idp:AdminSetUserPassword`, `cognito-idp:ListUsers` |
| GetUserFunction | `cognito-idp:ListUsers` (sub-filtered lookup returns the full attribute set) |
| UpdateUserFunction | `cognito-idp:ListUsers`, `cognito-idp:AdminUpdateUserAttributes` |
| DeleteUserFunction | `cognito-idp:ListUsers`, `cognito-idp:AdminDeleteUser` |

Example for `CreateUserFunction`:

```yaml
Policies:
  - PolicyName: create-user-cognito
    PolicyDocument:
      Version: "2012-10-17"
      Statement:
        - Effect: Allow
          Action: [cognito-idp:AdminCreateUser, cognito-idp:AdminSetUserPassword, cognito-idp:ListUsers]
          Resource: !GetAtt UsersUserPool.Arn
```

`ListUsers` is needed everywhere a `sub` must be resolved to a username (sections 4–5). Nothing else is granted: no wildcard resources, no write access to unrelated pools, no DynamoDB/S3/etc. at all, satisfying requirement 10.3. If an existing pool is used (section 12 assumption), the `Resource` becomes the parameterized pool ARN.

---

## 3. Lambda handler design

All four handlers implement the same skeleton; only parsing, validation, and the service call differ.

```java
public class CreateUserHandler implements RequestHandler<APIGatewayV2HTTPEvent, APIGatewayV2HTTPResponse> {
    private final UserService service = AppConfig.userService();   // cached per execution environment

    @Override
    public APIGatewayV2HTTPResponse handleRequest(APIGatewayV2HTTPEvent event, Context context) {
        String correlationId = event.getRequestContext().getRequestId();   // also context.getAwsRequestId()
        try {
            CreateUserRequest request = parseBody(event);                  // may throw ValidationException
            User user = service.createUser(request);
            return ApiResponse.json(201, user, Map.of("Location", "/users/" + user.id(),
                                                     "Content-Type", "application/json"));
        } catch (ApiException e) {
            return ApiResponse.error(e);                                   // Error body + Content-Type
        } catch (Exception e) {
            LOG.error("correlationId={} unhandled error", correlationId, e);
            return ApiResponse.error(new InternalErrorException());
        }
    }
}
```

### 3.1 Common behavior

- **Input**: `APIGatewayV2HTTPEvent` (payload format 2.0): `rawPath`, `pathParameters.id`, `body` (base64-decoded by the events library when `isBase64Encoded`), `headers`, request context.
- **Correlation**: the AWS request ID is logged with every log line for the invocation; no per-request UUID is generated (API Gateway already assigns one).
- **Output**: `APIGatewayV2HTTPResponse` with `statusCode`, `headers` (always `Content-Type: application/json` for bodies; `Location` on 201), and serialized body. `DELETE` success returns 204 with `null`/empty body and no `Content-Type`.
- **Auth in the handler**: authentication is fully delegated to API Gateway (requirements 7.1/7.2); handlers never parse or validate tokens. For ownership enforcement on protected routes, the handlers read the authorizer-forwarded `sub` claim from `requestContext.authorizer.jwt.claims` and pass it to the service (sections 4 and 8).

### 3.2 Per-handler detail

**CreateUserHandler (`POST /users`)**
- Parses the JSON body strictly: unknown top-level fields and missing/invalid fields are collected into `ErrorDetail` entries before any service call (section 7). Malformed JSON itself is a `VALIDATION_ERROR` with a body-level detail (`field: "$body"`).
- Calls `UserService.createUser(request)`.
- On success: 201, `Location: /users/{id}` (relative URI-reference exactly as the spec example shows), body is the serialized `User` (which by model construction never includes a password).
- `EmailConflictException` -> 409 with `EMAIL_ALREADY_EXISTS` body including the `details` entry (`field: email`, `message: email must be unique`). `ValidationException` -> 400.

**GetUserHandler (`GET /users/{id}`)**
- Validates `pathParameters.id` as an RFC 4122 UUID; failure -> 400 `VALIDATION_ERROR` (`field: "id"`, `message: "must be a valid UUID"`).
- Reads the caller's `sub` claim and calls `UserService.getUserById(callerId, id)`; returns 200 with the `User` body, or maps `UserNotFoundException` -> 404 (`USER_NOT_FOUND`, message `User not found`). A `callerId`/`id` mismatch also surfaces as 404 (section 8).
- 401 never originates here; API Gateway produces it before invocation and the edge tier conforms its body (section 2.4).

**UpdateUserHandler (`PUT /users/{id}`)**
- Validates `id` as UUID, then the body against the UpdateUserRequest rules: at least one of `firstName`/`lastName`/`email` present, each present field individually valid, `password` rejected explicitly (requirement 5.5), unknown fields rejected (5.4).
- Reads the caller's `sub` claim and calls `UserService.updateUser(callerId, id, request)`; returns 200 with the updated `User`. A `callerId`/`id` mismatch surfaces as 404, as on GET.
- Maps `UserNotFoundException` -> 404 and `EmailConflictException` -> 409 as in the spec.

**DeleteUserHandler (`DELETE /users/{id}`)**
- Validates `pathParameters.id` as an RFC 4122 UUID; failure -> 400 `VALIDATION_ERROR` (`field: "id"`, `message: "must be a valid UUID"`).
- Reads the caller's `sub` claim and calls `UserService.deleteUser(callerId, id)`. A `callerId`/`id` mismatch surfaces as 404, as on GET.
- Success: 204 with an empty body. `UserNotFoundException` -> 404.

`ApiResponse` (util) centralizes the JSON serialization of `ErrorResponse` and the status-code choice taken from each exception's `ApiException.httpStatus()`, so the mapping lives in exactly one place.

---

## 4. Service layer design

`UserService` (interface, implemented by `UserServiceImpl`, wired in `AppConfig`) exposes exactly four public methods, three of which are caller-aware (`callerId` is the authorizer-forwarded `sub` claim). The service layer contains all business rules; it depends only on `UserRepository` and domain models.

### createUser(CreateUserRequest): User

- Precondition: the request already passed handler-level field validation.
- Conflict pre-check: calls `repository.findByEmail(email)`; if a user exists, throw `EmailConflictException` with the spec-exact message and detail (`field: email`, `message: email must be unique`). This check exists so the 409 body matches requirement 1.4 deterministically rather than relying on Cognito's exception text.
- Delegates to `repository.create(request)`, which performs `AdminCreateUser` + `AdminSetUserPassword` (section 5).
- Returns the repository-mapped `User` (id from `sub`, `createdAt` from the Cognito create date).
- Repository-layer `EmailConflictException` (raised from `UsernameExistsException`/`AliasExistsException` during the unavoidable race between the pre-check and the create) propagates unchanged; the service does not retry.

### getUserById(String callerId, String id): User

- Validates that `id` is a non-null UUID string (defense in depth; the handler already checked).
- Ownership rule: when `callerId` does not equal `id`, throws `UserNotFoundException` so a caller can only read their own record (mapping rationale in section 8).
- Calls `repository.findById(id)`; a repository miss surfaces as `UserNotFoundException`, which the handler maps to 404 with `code` `USER_NOT_FOUND`, `message` `User not found`.
- Returns the mapped `User`.

### updateUser(String callerId, String id, UpdateUserRequest request): User

- Validation of "at least one field" and per-field rules has happened in the handler; the service re-asserts the non-empty precondition and throws `ValidationException` otherwise.
- Ownership rule: when `callerId` does not equal `id`, throws `UserNotFoundException` (rationale in section 8).
- Resolves the target user via `repository.findById(id)`; miss -> `UserNotFoundException` (requirement 4.3). This read also provides the pre-update state used to build the response.
- If `request.email()` is present and differs from the current email, runs the conflict pre-check `repository.findByEmail(newEmail)` and throws `EmailConflictException` when the email belongs to a different `sub` (requirement 4.5).
- Calls `repository.update(username, attributes)` with only the supplied fields.
- Returns `repository.findById(id)` (the updated user). `createdAt` is preserved because Cognito's `UserCreateDate` does not change on attribute updates.

### deleteUser(String callerId, String id): void

- Ownership rule: when `callerId` does not equal `id`, throws `UserNotFoundException` (rationale in section 8).
- Resolves `repository.findById(id)`; miss -> `UserNotFoundException` (requirement 6.3).
- Calls `repository.delete(username)` and returns normally; the handler renders 204.

Error translation responsibilities: the repository throws domain exceptions (`UserNotFoundException`, `EmailConflictException`, `InternalErrorException`) already, so the service mostly propagates them; the service is nonetheless the only layer allowed to decide business outcomes, and it converts any unexpected repository/runtime failure into `InternalErrorException` so handlers can never leak stack traces or SDK details into responses.

---

## 5. Repository layer design (Cognito integration)

`UserRepository` interface (domain types only):

```java
public interface UserRepository {
    User create(CreateUserRequest request);   // returns mapped user incl. sub and create date
    Optional<User> findById(String id);        // id is the Cognito sub
    Optional<User> findByEmail(String email); // uniqueness/conflict checks
    User updateAttributes(String username, Map<String, String> attributes);
    void delete(String username);
}
```

`CognitoUserRepository` wraps a single `CognitoIdentityProviderClient` (SDK v2) built once in `AppConfig` with the region from the Lambda environment and the pool ID from `USER_POOL_ID`.

### 5.1 Operation-to-Cognito-API mapping

| API operation | Repository method | Cognito calls | Notes |
|---|---|---|---|
| createUser | `create` | 1. `AdminCreateUser` (UserPoolId, Username = random UUID string, UserAttributes = email/given_name/family_name/email_verified=true, MessageAction = SUPPRESS, no delivery mediums). 2. `AdminSetUserPassword` (Username, Password, Permanent = true) | `AdminCreateUser` cannot set a permanent password in one call, and `SignUp` is not usable server-side without client credentials; the two-step admin flow satisfies requirement 9.3. `MessageAction: SUPPRESS` prevents Cognito sending invitation emails (email flows are out of scope, requirement 12.1). |
| getUser | `findById` | `ListUsers` (UserPoolId, Filter = `sub = "<id>"`) | Admin APIs address users by username, not `sub`; filtering `ListUsers` by `sub` is the supported way to resolve the API's UUID to a username. The returned `UserType` already carries `UserCreateDate` and all attributes, so no second call is needed. Empty result -> `Optional.empty()`. |
| email conflict checks | `findByEmail` | `ListUsers` (Filter = `email = "<address>"`) | Returns `Optional.empty()` when free. |
| updateUser | `updateAttributes` | `AdminUpdateUserAttributes` (UserPoolId, Username, UserAttributes = provided fields; when email changes, also set `email_verified = true`) | Only supplied fields are sent, so partial updates are naturally honored. |
| deleteUser | `delete` | `AdminDeleteUser` (UserPoolId, Username) | Irreversible removal from the pool. |

### 5.2 Attribute mapping (requirement 9.2)

| API field | Cognito source | Direction / notes |
|---|---|---|
| `User.id` | standard attribute `sub` | Write path: API never supplies `id`; it is generated by Cognito and read back after create. Read path: `sub` -> `User.id`. Lookup path: API `id` -> `ListUsers` filter on `sub`. |
| `User.firstName` | standard attribute `given_name` | Write path on create/update: `given_name` = request value. |
| `User.lastName` | standard attribute `family_name` | Same pattern as `given_name`. |
| `User.email` | standard attribute `email` (+ `email_verified = "true"` maintained by the system) | Uniqueness enforced by the pool's `email` alias. |
| `User.createdAt` | `UserCreateDate` metadata on `AdminCreateUser`/`ListUsers` results | Formatted to RFC 3339 with timezone via `DateTimeUtil` (e.g. `2024-01-15T10:30:00Z`). Never stored as a separate attribute. |
| `CreateUserRequest.password` | never stored as an attribute | Passed once to `AdminSetUserPassword`; Cognito stores only its hash. Never mapped into any model that can be serialized into a response. |

### 5.3 Cognito exception translation

All SDK calls share one wrapper that catches `CognitoIdentityProviderException` and maps:

| Cognito error (SDK exception / `awsErrorDetails().errorCode()`) | Domain exception | Reason |
|---|---|---|
| `UsernameExistsException` | `EmailConflictException` | Username collision; usernames are system-generated UUIDs, so in practice this indicates the reserved-email alias path. |
| `AliasExistsException` | `EmailConflictException` | Email alias claimed by another user — the authoritative conflict signal, including race-window cases on create/update. |
| `UserNotFoundExceptionException` | `UserNotFoundException` | Target of an admin operation no longer exists (delete/update race). |
| `InvalidParameterException`, `InvalidPasswordException`, `CodeMismatchException`, `ExpiredCodeException`, `TooManyRequestsException` | `ValidationException` (with a body-level detail) or `InternalErrorException` for throttling | Invalid parameters reaching Cognito mean validation gaps upstream; the detail carries the Cognito attribute name for diagnosis. Password-complexity rejections surface as 400 `VALIDATION_ERROR` on `field: password`. |
| any other `CognitoIdentityProviderException` / `SdkException` | `InternalErrorException` | Logged with full SDK detail; returned to the caller only as 500 `INTERNAL_ERROR`, message `An unexpected error occurred`. |

Throttling (`TooManyRequestsException`) is logged at WARN; retry-once with SDK-level backoff is left as a deliberate non-goal to keep behavior deterministic.

---

## 6. Exception handling strategy

Hierarchy (package `exception`):

```
ApiException (abstract; ErrorCode code(); int httpStatus(); String message(); List<ErrorDetail> details())
├── ValidationException      (400, VALIDATION_ERROR,    message "Request validation failed", details required)
├── UnauthorizedException    (401, UNAUTHORIZED,        message "Missing or invalid JWT bearer token")
├── UserNotFoundException     (404, USER_NOT_FOUND,      message "User not found")
├── EmailConflictException   (409, EMAIL_ALREADY_EXISTS, message "A user with this email already exists",
│                            details: [{field: email, message: email must be unique}])
└── InternalErrorException    (500, INTERNAL_ERROR,      message "An unexpected error occurred")
```

`UnauthorizedException` exists for defense in depth (handler-level detection of a missing authorizer context); in normal operation 401s are produced by API Gateway and their bodies are conformed to the `Error` schema by the CloudFront origin-response rewrite (section 2.4).

| Exception | HTTP | `error.code` | `message` | `details` |
|---|---|---|---|---|
| `ValidationException` | 400 | `VALIDATION_ERROR` | `Request validation failed` | one entry per failing field: `{field, message}` |
| Unauthorized (API Gateway + edge tier) | 401 | `UNAUTHORIZED` | `Missing or invalid JWT bearer token` | omitted |
| `UserNotFoundException` | 404 | `USER_NOT_FOUND` | `User not found` | omitted |
| `EmailConflictException` | 409 | `EMAIL_ALREADY_EXISTS` | `A user with this email already exists` | `[{field: "email", message: "email must be unique"}]` |
| `InternalErrorException` | 500 | `INTERNAL_ERROR` | `An unexpected error occurred` | omitted |

`ApiResponse.error(ApiException)` renders the `ErrorResponse` model and always sets `Content-Type: application/json` (requirement 8.4). The 500 path is not part of the contract's declared responses, but it is the safe fallback for unexpected failures; its body still conforms to the `Error` schema.

---

## 7. Input validation strategy

**Approach: custom validators in the `validator` package, invoked by the handlers before any service call.** A Bean Validation (Jakarta `@NotNull`, `@Size`, `@Email`, `@Pattern`) implementation would express the same rules and is a reasonable alternative; it is not chosen because bean-validation activation adds runtime scanning cost on cold start and because two contract features need bespoke handling anyway: `additionalProperties: false` (unknown-field detection with field-name reporting) and aggregated multi-field `details` output. The custom validators are ~100 lines total and fully unit-testable.

Parsing pipeline (shared by create/update handlers):

1. Jackson reads the body into a `JsonNode`; missing body -> `ValidationException` with `field: "$body"`.
2. Unknown top-level properties are compared against the schema's allow-list and each offender becomes `{field: <name>, message: "unknown field"}` (requirements 2.5, 5.4).
3. Known properties are bound into the request model; type mismatches become field-level details.
4. Field rules run and accumulate details.

**CreateUserRequest rules** (requirements 2.1–2.4):

| Field | Constraint | Failure detail message |
|---|---|---|
| `firstName` | present, trimmed length 1–100 | `must be between 1 and 100 characters` |
| `lastName` | present, trimmed length 1–100 | `must be between 1 and 100 characters` |
| `email` | present, RFC 5322-ish syntax check (regex + single `@`, non-empty local/domain parts) | `must be a valid email address` |
| `password` | present, length 8–16 (character content itself left to Cognito policy; only length is contract-enforced) | `must be between 8 and 16 characters` |
| (body) | no additional properties | `unknown field` |

**UpdateUserRequest rules** (requirements 5.1–5.5):

| Field | Constraint |
|---|---|
| (body) | at least one of `firstName`/`lastName`/`email` present (`minProperties: 1`); otherwise `field: "$body"`, `message: "at least one field is required"` |
| `firstName` | if present: trimmed length 1–100 |
| `lastName` | if present: trimmed length 1–100 |
| `email` | if present: valid email syntax |
| `password` | rejected outright: `{field: "password", message: "password cannot be updated via this endpoint"}` |
| (body) | no additional properties |

**Path parameter** (`UserId`, all three `{id}` routes): `UuidValidator` parses with `java.util.UUID.fromString` plus canonical-format normalization; failure -> `ValidationException` detail `{field: "id", message: "must be a valid UUID"}` (requirements 3.4, 6.4).

All validators return `List<ErrorDetail>`; a non-empty list causes the handler to throw `ValidationException(details)` once, producing a single 400 response listing every failing field, satisfying requirement 8.2.

---

## 8. Security and authorization

**JWT authorizer configuration (API Gateway HTTP API):**
- Token source: `Authorization` request header, expected form `Bearer <token>` (`identitySource: $request.header.Authorization`), matching the spec's `http bearer / bearerFormat: JWT` security scheme.
- Issuer: `https://cognito-idp.<region>.amazonaws.com/<userPoolId>`.
- Audience: the User Pool app client ID; the authorizer validates the token's `client_id`/`aud` claim against it, plus signature, `iss`, and `exp`.
- Required claims: those natively enforced by the JWT authorizer (`iss`, `exp`, audience), plus the `sub` claim that HTTP APIs forward to the integration in `requestContext.authorizer.jwt.claims`; the ownership rule consumes exactly that claim.

**Public vs protected routes:**
- `POST /users` carries `security: []` in the OpenAPI definition, so API Gateway invokes `CreateUserFunction` with no `Authorization` header required (requirements 1.2, 7.3). The function performs its own field validation only.
- `GET`, `PUT`, `DELETE /users/{id}` inherit the document-level `bearerAuth` default; requests lacking a token, carrying an expired/malformed token, or carrying a token from a different issuer/audience are rejected by API Gateway with 401 before any Lambda invocation (requirements 7.1, 7.2).

**401 response semantics.** The contract requires a 401 `Error` body with `code: UNAUTHORIZED` and `message: "Missing or invalid JWT bearer token"` (requirements 3.2, 4.2, 6.2). Authorizer rejections are produced by API Gateway; because HTTP APIs cannot template those bodies, the CloudFront origin-response rewrite (section 2.4) replaces them with the contract-shaped JSON and `Content-Type: application/json`. The contract status code 401 and the JSON content type are therefore guaranteed on every path clients can observe through the public distribution domain.

**Ownership enforcement.** Any valid token authenticates, but authorization is record-scoped: on `GET`, `PUT`, and `DELETE /users/{id}`, the handler forwards the token's `sub` claim and the service requires it to equal the path `id`; a mismatch returns 404 `USER_NOT_FOUND`. The contract declares no 403 response for these routes, so a not-found result avoids both inventing an undocumented status code and leaking the existence of other users' records.

**Password handling.** The password exists only inside the create request object in memory and in the single `AdminSetUserPassword` call. It is excluded from logs, metrics, and every response model.

---

## 9. IAM roles

Each `AWS::Serverless::Function` gets its own execution role (SAM-generated) with exactly one additional inline policy, scoped to `!GetAtt UsersUserPool.Arn` — never `*` or account-wide — satisfying requirement 10.3:

- `CreateUserFunction`: `cognito-idp:AdminCreateUser`, `cognito-idp:AdminSetUserPassword`, `cognito-idp:ListUsers`.
- `GetUserFunction`: `cognito-idp:ListUsers`.
- `UpdateUserFunction`: `cognito-idp:ListUsers`, `cognito-idp:AdminUpdateUserAttributes`.
- `DeleteUserFunction`: `cognito-idp:ListUsers`, `cognito-idp:AdminDeleteUser`.

Notes:
- `ListUsers` is included wherever a `sub` must be resolved to a username; it is read-only and cannot modify pool state.
- No function receives the union of actions; e.g. the create function cannot delete users, and only the create function may set passwords.
- The authorizer's claim forwarding (`requestContext.authorizer.jwt.claims`) requires no IAM permissions and no additional Lambda permissions; the ownership check is pure in-function logic.
- No KMS, DynamoDB, S3, or Secrets Manager permissions are granted anywhere; the pool ID and client ID are plain (non-secret) configuration values delivered as environment variables (requirement 10.5).

---

## 10. Non-functional aspects

### Logging
- All layers log via the Lambda logger (`context.getLogger()`) or a thin SLF4J-to-Lambda adapter; every line is prefixed with the AWS request ID as the correlation identifier, plus stage from the event if present.
- **Handler**: request start (route, correlation ID), validation outcome (field names only, never values — emails and passwords are not logged), response status code, duration.
- **Service**: business decisions — conflict pre-check outcomes (email taken/free), user resolution by `sub` (the UUID only), update field names applied.
- **Repository**: one INFO line per Cognito call with the operation name (`AdminCreateUser`, `ListUsers`, ...) and latency; WARN/ERROR lines include the Cognito error code and message for translated exceptions, with stack traces only for `InternalErrorException` paths.
- No request bodies, passwords, emails, or bearer tokens are ever logged.

### Metrics and observability
- Structured JSON logs for straightforward CloudWatch Logs Insights queries (requests, errors, latency per route).
- Lambda-native CloudWatch metrics per function: `Invocations`, `Errors`, `Duration`, `Throttles`, plus `InitDuration` from cold-start logs — this is the primary latency/error-rate signal and satisfies requirement 11.1's init budget monitoring.
- `UsersHttpApi` contributes `Count`, `4xxError`, `5xxError`, `Latency` per route in CloudWatch under `AWS/ApiGateway`.
- One custom metric emitted from the repository layer as structured log (metric-on-log): `CognitoCallOutcome{operation, errorClass}` to separate Cognito-origin failures (e.g. `AliasExistsException`, throttling) from generic 5xx.
- No dashboards/alarms are deployed by this template; they belong to the surrounding platform stack (open question in section 12).

### Configuration
- Function environment variables (requirement 10.5): `USER_POOL_ID`, `USER_POOL_CLIENT_ID`, plus `AWS_REGION` provided by Lambda.
- SAM template parameters: `StageName` (default `prod`) and cold-start knobs (`FunctionMemorySize` default 1024, `ReservedConcurrency` default unset); the edge stack takes only the main stack's HTTP API endpoint as its input parameter. Region and issuer URL are derived, never configured separately, so they cannot drift from the deployed pool.
- Deployment regions: the edge stack is fixed to us-east-1 (Lambda@Edge requirement); the main stack may deploy to any region, and the CloudFront distribution makes the public endpoint region-agnostic.

---

## 11. Testing strategy

### Unit tests (JUnit 5 + Mockito, `mvn test`)
- **Validators**: table-driven tests covering every row of the constraint tables in section 7 — each required field's absence, each length boundary (0, 1, 100, 101), email syntax cases, unknown-field rejection, `minProperties: 1`, `password`-in-update rejection, and UUID path-parameter validity.
- **Repository** (`CognitoUserRepository`): mock `CognitoIdentityProviderClient`; assert the exact `AdminCreateUser` request (attributes, `MessageAction: SUPPRESS`, generated username shape), the `AdminSetUserPassword` call with `Permanent = true`, the `ListUsers` filter strings for `sub`/`email`, the `AdminUpdateUserAttributes` attribute set for each update combination, and `AdminDeleteUser` parameters; assert attribute-to-model mapping (`sub`, `given_name`, `family_name`, `email`, RFC 3339 `UserCreateDate`) and every exception-translation row in section 5.3.
- **Service**: mock `UserRepository`; cover the conflict pre-check paths (create-with-existing-email -> `EmailConflictException`; update to another user's email -> 409 mapping), not-found paths, update-orchestration (only supplied fields forwarded), and the unexpected-failure -> `InternalErrorException` wrapping.
- **Handlers**: build `APIGatewayV2HTTPEvent` fixtures per route; assert status codes (201/200/204), `Location` header value format `/users/{id}`, `Content-Type: application/json`, body JSON shape, 400/404/409 bodies including `details` arrays, the password-free response body, and the empty 204 body.

### Contract conformance
A dedicated test serializes the handler's success and error outputs and validates them against `user-api.yaml` schemas (`User`, `Error`, `CreateUserRequest`, `UpdateUserRequest`) using an OpenAPI-aware JSON schema validator, guaranteeing field-for-field alignment (including `additionalProperties: false`) rather than hand-maintained expected strings.

### Integration tests (deployed environment)
- Deploy the edge stack to us-east-1 first, then `sam build && sam deploy` the main stack into a dedicated sandbox account/region (LocalStack is not used because the design leans on Cognito admin APIs, HTTP API JWT authorizers, and Lambda@Edge behavior that local emulation does not cover faithfully).
- `scripts/smoke-tests.sh` then exercises the full matrix against the distribution domain:
  - POST /users valid -> 201, `Location`, body matches contract; password absent from body.
  - POST /users duplicate email -> 409 `EMAIL_ALREADY_EXISTS` with the `details` entry.
  - POST /users each invalid-field case -> 400 with per-field `details`.
  - POST /users with an unknown extra field -> 400.
  - Unauthenticated GET/PUT/DELETE -> 401 with the contract `Error` body (`code: UNAUTHORIZED`) and `Content-Type: application/json`, asserted through the distribution domain.
  - Token minted via `aws cognito-idp initiate-auth` (SRP) against the sandbox pool -> authenticated GET/PUT/DELETE happy paths, unknown-UUID -> 404, invalid-UUID -> 400, PUT email collision -> 409, PUT empty body -> 400, PUT with `password` -> 400, DELETE -> 204 and subsequent GET -> 404.
  - Authenticated GET/PUT/DELETE targeting another user's UUID -> 404 `USER_NOT_FOUND` (ownership enforcement).
- Each smoke run asserts response JSON against the OpenAPI schemas (same validator asset as the unit-level contract tests) and tears the created users down via `admin-delete-user`.

---

## 12. Assumptions and open questions

Assumptions not stated verbatim in the spec/requirements:

1. **User Pool is stack-created** (confirmed decision): the pool and its app client are created and owned by this template; no external-pool parameters exist anywhere in the design.
2. **Cognito attribute names**: `given_name`, `family_name`, `email`, and `sub` as standard attributes (mandated by requirement 9.2), with `email_verified` maintained as `"true"` by the system so no verification flow is needed; no custom attributes are introduced.
3. **Username strategy**: Cognito usernames are system-generated opaque UUID strings; `email` is an alias attribute so Cognito enforces email uniqueness (`AliasExistsException` -> 409). Username is immutable, so an email change does not rewrite it; user identity in the API always resolves through `sub`, never the username.
4. **Password character policy**: the contract only constrains password length (8–16). The pool additionally enforces complexity (upper/lower/digit/symbol); a password that passes length validation but fails complexity surfaces as 400 `VALIDATION_ERROR` with `field: password`. If the product owner wants the API to pre-validate complexity identically, that is a small validator addition.
5. **Email change semantics on update**: updating `email` writes the new address and keeps it verified; Cognito cannot send change-notification emails here (verification flows are out of scope, requirement 12.1).
6. **Conflict race window**: the `ListUsers` email pre-check plus Cognito alias enforcement means a race is caught by `AliasExistsException`, still returned as the contract 409 body.
7. **401 body conformance mechanism**: authorizer 401 bodies are rewritten to the contract `Error` schema by the CloudFront origin-response Lambda@Edge function (section 2.4). Lambda@Edge supports only Node.js/Python runtimes (not Java), so that one infrastructure-only function is Node.js — the single non-Java component of the system.
8. **Ownership enforcement** (confirmed decision): callers may GET/PUT/DELETE only their own record; the token's `sub` must equal the path `id`, and mismatches return 404 `USER_NOT_FOUND` because the contract declares no 403 response for these routes.
9. **Cold start**: no reserved/provisioned concurrency and no SnapStart in the initial template; the trade-off is documented (section 2.6) per requirement 10.4, with SnapStart named as the follow-up lever.
10. **`createdAt`**: sourced exclusively from Cognito `UserCreateDate`; it does not change on updates.
11. **No CORS** is configured because the contract says nothing about browser origins.
12. **Claim-forwarding reliance**: ownership enforcement depends on HTTP API forwarding JWT claims to the integration (`requestContext.authorizer.jwt.claims`); this is asserted in the integration tests.

Open questions for the product owner/architect:

1. Is pre-validating password complexity in the API desirable (assumption 4), or is a Cognito-originated 400 acceptable?
2. Are dashboards/alarms (p99 latency, 5xx rate, `InitDuration`) expected from this stack or from the platform stack?
3. Should SnapStart be enabled from day one, accepting version-pinned deployments, instead of paying cold-start latency on first requests?
4. Retention/deletion semantics: is immediate, irreversible `AdminDeleteUser` acceptable, or is a soft-delete state required later? (The contract only defines hard delete.)
5. The HTTP API endpoint stays directly reachable behind CloudFront and would serve API Gateway's default 401 body there. Should that surface be locked down (e.g. no default-stage URL published, WAF rule, or private integration), or is keeping it as an internal/testing endpoint acceptable?
6. The Lambda@Edge rewrite adds a us-east-1 stack, an extra deployment step, and a small per-response latency cost. Confirm that trade-off is acceptable versus relaxing strict 401 body conformance.

---

## 13. Implementation task list for an AI coding agent

1. Create the Maven project skeleton: root `pom.xml` with `java21`, dependencies `aws-lambda-java-core`, `aws-lambda-java-events`, `software.amazon.awssdk:cognitoidentityprovider`, Jackson `jackson-databind`, JUnit 5, Mockito; add the Shade packaging configuration producing a single deployable jar; copy `user-api.yaml` to the project root and create the `edge/` and `scripts/` directories.
2. Create package `com.example.usersapi.model` with records `User(id, firstName, lastName, email, createdAt)`, `CreateUserRequest(firstName, lastName, email, password)`, `UpdateUserRequest(firstName, lastName, email)`, `ErrorDetail(field, message)`, `ErrorResponse(code, message, details)`, and enum `ErrorCode` with values `VALIDATION_ERROR`, `UNAUTHORIZED`, `USER_NOT_FOUND`, `EMAIL_ALREADY_EXISTS`, `INTERNAL_ERROR`; annotate for exact contract JSON (no extra properties serialized).
3. Create package `exception` with `ApiException` (abstract `code()`, `httpStatus()`, `message()`, `details()`) and subclasses `ValidationException`, `UnauthorizedException`, `UserNotFoundException`, `EmailConflictException`, `InternalErrorException`, carrying the codes/statuses/messages from section 6.
4. Create package `util` with `Json` (strict parse-to-`JsonNode`, unknown-field extraction, model serialization) and `DateTimeUtil` (`Instant` <-> RFC 3339 string with timezone).
5. Create package `validator` with `CreateUserRequestValidator`, `UpdateUserRequestValidator` (each returning `List<ErrorDetail>` per section 7's tables) and `UuidValidator`.
6. Create package `repository` with interface `UserRepository` (`create`, `findById`, `findByEmail`, `updateAttributes`, `delete`) declaring domain types and domain exceptions only.
7. Implement `CognitoUserRepository` in the same package: build `AdminCreateUser` (SUPPRESS, generated UUID username, email/given_name/family_name/email_verified attributes), follow with `AdminSetUserPassword` (permanent); `ListUsers` filtered by `sub`/`email`; `AdminUpdateUserAttributes`; `AdminDeleteUser`; implement the attribute mapping table (section 5.2) and the Cognito exception translation table (section 5.3).
8. Create package `service` with interface `UserService` using caller-aware signatures — `createUser(request)`, `getUserById(callerId, id)`, `updateUser(callerId, id, request)`, `deleteUser(callerId, id)` — and implementation `UserServiceImpl` wired to `UserRepository`, implementing the business rules of section 4 (ownership mismatch -> `UserNotFoundException`, conflict pre-checks, not-found translation, update orchestration, unexpected-error wrapping).
9. Create package `config` with `AppConfig` holding lazily-initialized static `CognitoIdentityProviderClient`, `ObjectMapper`, validators, repository, and `UserService` (single client per execution environment, requirement 11.3), reading `USER_POOL_ID`/`USER_POOL_CLIENT_ID` from the environment.
10. Create package `handler` with `ApiResponse` helper (JSON responses, `Location` on 201, `Content-Type` handling, exception rendering) and implement `CreateUserHandler`, `GetUserHandler`, `UpdateUserHandler`, `DeleteUserHandler` as `RequestHandler<APIGatewayV2HTTPEvent, APIGatewayV2HTTPResponse>` per section 3, including correlation-ID logging, extraction of the authorizer-forwarded `sub` claim for the protected handlers, and the 500 fallback.
11. Write unit tests for validators, repository (mocked SDK client incl. request-shape assertions and exception translation), service (mocked repository), and all four handlers (event fixtures, status/header/body assertions, password-absence assertion).
12. Add the OpenAPI contract-conformance test that validates serialized success/error outputs against the schemas in `user-api.yaml`.
13. Create `template.yaml`: `AWS::Cognito::UserPool` + `AWS::Cognito::UserPoolClient` per section 2.2; four `AWS::Serverless::Function` resources (`java21`, handler FQNs, `MemorySize: 1024`, `Timeout: 20`, `USER_POOL_ID`/`USER_POOL_CLIENT_ID` env vars, per-function least-privilege policies per section 9); `AWS::Serverless::HttpApi` with inline `DefinitionBody` (routes, JWT authorizer with issuer/audience/identity source, per-route Lambda integrations, `security: []` on POST /users, `StageName`); the four scoped `AWS::Lambda::Permission` resources; and stack outputs for the HTTP API endpoint.
14. Add SAM parameters `StageName`, `FunctionMemorySize`, `ReservedConcurrency`.
15. Create `edge/template.yaml` defining a Node.js Lambda@Edge origin-response function that rewrites origin 401 responses to the contract `Error` JSON (`code: UNAUTHORIZED`, `message: "Missing or invalid JWT bearer token"`) with `Content-Type: application/json`; publish a version-qualified function ARN as that stack's output (stack deploys in us-east-1).
16. Add the `AWS::CloudFront::Distribution` resource to `template.yaml`: HTTP API origin (from the HttpApi endpoint output), caching disabled, methods/headers forwarded, origin-response association referencing the edge function's qualified ARN, and a stack output exposing the distribution domain as the API's public base URL.
17. Implement ownership enforcement end to end: handlers read `requestContext.authorizer.jwt.claims.sub` and pass `callerId` into `UserService.getUserById/updateUser/deleteUser`; the service throws `UserNotFoundException` on mismatch; extend unit and contract tests with `callerId`/`id` mismatch cases asserting 404 bodies.
18. Add `scripts/smoke-tests.sh` implementing the deployed matrix of section 11 through the distribution domain (token minting via the sandbox client; status/body assertions including the contract-shaped 401 body and the ownership 404 cases; schema validation; cleanup).
19. Run `mvn verify`, then `sam build` and `sam validate`; deploy the edge stack first (us-east-1), then the main stack; execute the smoke tests and iterate until all contract assertions pass.
20. Update this document's assumptions/open-questions list with anything learned during implementation (notably the claim-forwarding behavior of assumption 12 and the direct-endpoint exposure of open question 5).
