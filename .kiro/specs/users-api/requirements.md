# Requirements Document

## Introduction

This document specifies the requirements for a Users API implemented on AWS Lambda with Java 21, exposed through Amazon API Gateway (HTTP API), and backed by Amazon Cognito as the sole user data store. The API covers user registration, retrieval, update, and deletion as defined in `user-api.yaml` version 1.0.0.

Email verification, password reset, and social login are explicitly out of scope for this version.

## Glossary

| Term | Definition |
|---|---|
| **System** | The Users API: the set of AWS Lambda functions, API Gateway routes, and Cognito integration that together serve user management requests. |
| **Caller** | Any HTTP client sending a request to the API. |
| **Authenticated Caller** | A Caller presenting a valid, non-expired Cognito JWT bearer token in the `Authorization` header. |
| **Cognito User Pool** | The Amazon Cognito User Pool that is the sole system of record for all user data. |
| **JWT Authorizer** | The API Gateway JWT authorizer configured to validate tokens issued by the Cognito User Pool. |
| **User** | A resource stored in the Cognito User Pool, identified by a server-generated UUID, and represented by `firstName`, `lastName`, `email`, and `createdAt`. |
| **CreateUserRequest** | The JSON request body for the `POST /users` endpoint, containing `firstName`, `lastName`, `email`, and `password`. |
| **UpdateUserRequest** | The JSON request body for the `PUT /users/{id}` endpoint, containing at least one of `firstName`, `lastName`, or `email`. |
| **User response** | The JSON representation of a User as returned by the API: `id`, `firstName`, `lastName`, `email`, `createdAt`. The `password` field is never included. |
| **Error response** | A JSON object with a machine-readable `code`, a human-readable `message`, and an optional `details` array of field-level errors. |
| **UUID** | A Universally Unique Identifier in the format defined by RFC 4122. |
| **RFC 3339 timestamp** | A date-time string with timezone information, e.g. `2024-01-15T10:30:00Z`. |
| **Lambda execution role** | The IAM role assumed by a Lambda function when it runs. |
| **SAM** | AWS Serverless Application Model — the IaC framework used to define and deploy all infrastructure. |
| **Cold start** | The initialisation latency incurred when Lambda provisions a new execution environment for a function. |

---

## Requirements

### Requirement 1: User Registration (POST /users)

**User Story:** As a Caller, I want to register a new user by providing a first name, last name, email address, and password so that the user is created in the system and I receive the user's details and a link to the new resource.

#### Acceptance Criteria

1.1 WHEN a Caller sends a `POST /users` request with a valid CreateUserRequest body, THE SYSTEM SHALL create the user in the Cognito User Pool, return HTTP 201, include the User response body (excluding the password), and include a `Location` response header containing the URI of the newly created user in the format `/users/{id}`.

1.2 WHEN a Caller sends a `POST /users` request, THE SYSTEM SHALL accept the request without requiring an `Authorization` header (the endpoint is public and exempt from the JWT Authorizer).

1.3 WHEN the Cognito User Pool confirms the user has been created, THE SYSTEM SHALL populate the `id` field with the Cognito-assigned UUID and the `createdAt` field with the creation timestamp in RFC 3339 format.

1.4 WHEN a Caller sends a `POST /users` request and the `email` value already exists in the Cognito User Pool, THE SYSTEM SHALL return HTTP 409 with an Error response body where `code` is `EMAIL_ALREADY_EXISTS`, `message` is `"A user with this email already exists"`, and `details` contains one entry with `field: "email"` and `message: "email must be unique"`.

1.5 WHEN a Caller sends a `POST /users` request with an invalid or missing field, THE SYSTEM SHALL return HTTP 400 with an Error response body where `code` is `VALIDATION_ERROR`, `message` is `"Request validation failed"`, and `details` lists each failing field and the reason.

---

### Requirement 2: Input Validation — CreateUserRequest

**User Story:** As a system operator, I want all inbound user-creation payloads validated against defined rules before any Cognito call is made so that invalid data never reaches the user store.

#### Acceptance Criteria

2.1 WHEN a CreateUserRequest is received, THE SYSTEM SHALL reject the request with HTTP 400 if `firstName` is absent, empty, or longer than 100 characters.

2.2 WHEN a CreateUserRequest is received, THE SYSTEM SHALL reject the request with HTTP 400 if `lastName` is absent, empty, or longer than 100 characters.

2.3 WHEN a CreateUserRequest is received, THE SYSTEM SHALL reject the request with HTTP 400 if `email` is absent or not a syntactically valid email address.

2.4 WHEN a CreateUserRequest is received, THE SYSTEM SHALL reject the request with HTTP 400 if `password` is absent, shorter than 8 characters, or longer than 16 characters.

2.5 WHEN a CreateUserRequest is received, THE SYSTEM SHALL reject the request with HTTP 400 if the body contains any property not defined in the CreateUserRequest schema (no additional properties).

---

### Requirement 3: Retrieve User (GET /users/{id})

**User Story:** As an Authenticated Caller, I want to retrieve the details of a specific user by their ID so that I can display or process that user's information.

#### Acceptance Criteria

3.1 WHEN an Authenticated Caller sends a `GET /users/{id}` request and the `id` matches a user in the Cognito User Pool, THE SYSTEM SHALL return HTTP 200 with the User response body for that user.

3.2 WHEN a Caller sends a `GET /users/{id}` request without a valid JWT bearer token, THE SYSTEM SHALL return HTTP 401 with an Error response body where `code` is `UNAUTHORIZED` and `message` is `"Missing or invalid JWT bearer token"`.

3.3 WHEN an Authenticated Caller sends a `GET /users/{id}` request and no user with that `id` exists in the Cognito User Pool, THE SYSTEM SHALL return HTTP 404 with an Error response body where `code` is `USER_NOT_FOUND` and `message` is `"User not found"`.

3.4 WHEN an Authenticated Caller sends a `GET /users/{id}` request and the `id` path parameter is not a valid UUID, THE SYSTEM SHALL return HTTP 400 with an Error response body where `code` is `VALIDATION_ERROR`.

---

### Requirement 4: Update User (PUT /users/{id})

**User Story:** As an Authenticated Caller, I want to update a user's first name, last name, and/or email address so that the Cognito User Pool reflects the corrected information.

#### Acceptance Criteria

4.1 WHEN an Authenticated Caller sends a `PUT /users/{id}` request with a valid UpdateUserRequest body and the `id` matches a user in the Cognito User Pool, THE SYSTEM SHALL apply the provided field changes to the user in the Cognito User Pool and return HTTP 200 with the updated User response body.

4.2 WHEN a Caller sends a `PUT /users/{id}` request without a valid JWT bearer token, THE SYSTEM SHALL return HTTP 401 with an Error response body where `code` is `UNAUTHORIZED` and `message` is `"Missing or invalid JWT bearer token"`.

4.3 WHEN an Authenticated Caller sends a `PUT /users/{id}` request and no user with that `id` exists in the Cognito User Pool, THE SYSTEM SHALL return HTTP 404 with an Error response body where `code` is `USER_NOT_FOUND` and `message` is `"User not found"`.

4.4 WHEN an Authenticated Caller sends a `PUT /users/{id}` request with an UpdateUserRequest body that contains no properties, THE SYSTEM SHALL return HTTP 400 with an Error response body where `code` is `VALIDATION_ERROR`.

4.5 WHEN an Authenticated Caller sends a `PUT /users/{id}` request and the `email` value in the request body already belongs to a different user in the Cognito User Pool, THE SYSTEM SHALL return HTTP 409 with an Error response body where `code` is `EMAIL_ALREADY_EXISTS`.

4.6 WHEN an Authenticated Caller sends a `PUT /users/{id}` request with an invalid field value, THE SYSTEM SHALL return HTTP 400 with an Error response body where `code` is `VALIDATION_ERROR` and `details` lists each failing field and the reason.

---

### Requirement 5: Input Validation — UpdateUserRequest

**User Story:** As a system operator, I want all inbound user-update payloads validated before any Cognito call is made so that partial or malformed updates never reach the user store.

#### Acceptance Criteria

5.1 WHEN an UpdateUserRequest is received with a `firstName` field, THE SYSTEM SHALL reject the request with HTTP 400 if `firstName` is empty or longer than 100 characters.

5.2 WHEN an UpdateUserRequest is received with a `lastName` field, THE SYSTEM SHALL reject the request with HTTP 400 if `lastName` is empty or longer than 100 characters.

5.3 WHEN an UpdateUserRequest is received with an `email` field, THE SYSTEM SHALL reject the request with HTTP 400 if `email` is not a syntactically valid email address.

5.4 WHEN an UpdateUserRequest is received, THE SYSTEM SHALL reject the request with HTTP 400 if the body contains any property not defined in the UpdateUserRequest schema (no additional properties).

5.5 WHEN an UpdateUserRequest is received, THE SYSTEM SHALL reject the request with HTTP 400 if the `password` field is included (password updates are not permitted via this endpoint).

---

### Requirement 6: Delete User (DELETE /users/{id})

**User Story:** As an Authenticated Caller, I want to delete a user by their ID so that the user is permanently removed from the Cognito User Pool.

#### Acceptance Criteria

6.1 WHEN an Authenticated Caller sends a `DELETE /users/{id}` request and the `id` matches a user in the Cognito User Pool, THE SYSTEM SHALL delete the user from the Cognito User Pool and return HTTP 204 with no response body.

6.2 WHEN a Caller sends a `DELETE /users/{id}` request without a valid JWT bearer token, THE SYSTEM SHALL return HTTP 401 with an Error response body where `code` is `UNAUTHORIZED` and `message` is `"Missing or invalid JWT bearer token"`.

6.3 WHEN an Authenticated Caller sends a `DELETE /users/{id}` request and no user with that `id` exists in the Cognito User Pool, THE SYSTEM SHALL return HTTP 404 with an Error response body where `code` is `USER_NOT_FOUND` and `message` is `"User not found"`.

6.4 WHEN an Authenticated Caller sends a `DELETE /users/{id}` request and the `id` path parameter is not a valid UUID, THE SYSTEM SHALL return HTTP 400 with an Error response body where `code` is `VALIDATION_ERROR`.

---

### Requirement 7: Authentication and Authorization

**User Story:** As a system operator, I want all non-public endpoints protected by the API Gateway JWT Authorizer so that only callers with a valid Cognito-issued token can access user data.

#### Acceptance Criteria

7.1 WHEN the API Gateway receives a request to `GET /users/{id}`, `PUT /users/{id}`, or `DELETE /users/{id}` without an `Authorization: Bearer <token>` header, THE SYSTEM SHALL reject the request with HTTP 401 before the Lambda function is invoked.

7.2 WHEN the API Gateway receives a request to `GET /users/{id}`, `PUT /users/{id}`, or `DELETE /users/{id}` with a JWT that is expired, malformed, or not issued by the configured Cognito User Pool, THE SYSTEM SHALL reject the request with HTTP 401 before the Lambda function is invoked.

7.3 WHEN the API Gateway receives a request to `POST /users`, THE SYSTEM SHALL route the request to the Lambda function without requiring any `Authorization` header.

---

### Requirement 8: Error Response Format

**User Story:** As a Caller, I want all error responses to follow a consistent JSON structure so that my client can reliably parse and display error information.

#### Acceptance Criteria

8.1 WHEN THE SYSTEM returns any HTTP 4xx response, THE SYSTEM SHALL include a JSON body conforming to the Error schema: a required `code` string, a required `message` string, and an optional `details` array where each entry has a `field` string and a `message` string.

8.2 WHEN THE SYSTEM returns a validation error (HTTP 400), THE SYSTEM SHALL populate the `details` array with one entry per failing field.

8.3 WHEN THE SYSTEM returns a non-validation 4xx error (HTTP 401, 404, 409), THE SYSTEM SHALL set `code` and `message` as defined per endpoint and MAY omit `details` unless field-level context is available.

8.4 WHEN THE SYSTEM returns any error response, THE SYSTEM SHALL set the `Content-Type` response header to `application/json`.

---

### Requirement 9: Data Storage — Cognito as System of Record

**User Story:** As a system operator, I want all user data to be stored in and retrieved from the Cognito User Pool exclusively so that no secondary database is needed and data consistency is guaranteed.

#### Acceptance Criteria

9.1 WHEN THE SYSTEM creates, retrieves, updates, or deletes a user, THE SYSTEM SHALL perform those operations directly against the Cognito User Pool using the AWS SDK and SHALL NOT write to or read from any external database or persistent store.

9.2 WHEN THE SYSTEM maps a Cognito User Pool user to a User response, THE SYSTEM SHALL map the Cognito `sub` attribute to `id`, the `given_name` attribute to `firstName`, the `family_name` attribute to `lastName`, the `email` attribute to `email`, and the `UserCreateDate` metadata to `createdAt` in RFC 3339 format.

9.3 WHEN THE SYSTEM stores a new user in the Cognito User Pool, THE SYSTEM SHALL set the user's password using the value provided in the CreateUserRequest and SHALL NOT store the password in any other location.

---

### Requirement 10: Infrastructure — AWS SAM and Lambda

**User Story:** As a system operator, I want the entire API infrastructure defined as code using AWS SAM so that the system can be deployed, updated, and torn down reproducibly.

#### Acceptance Criteria

10.1 WHEN the SAM template is deployed, THE SYSTEM SHALL define an API Gateway HTTP API with a JWT Authorizer configured to validate tokens from the Cognito User Pool.

10.2 WHEN the SAM template is deployed, THE SYSTEM SHALL define one or more Lambda functions using the Java 21 runtime to handle the four API operations: create user, get user, update user, and delete user.

10.3 WHEN the SAM template is deployed, THE SYSTEM SHALL configure the Lambda execution role with the minimum IAM permissions required to call only the Cognito User Pool API actions used by the function (least-privilege principle).

10.4 WHEN the SAM template is deployed, THE SYSTEM SHALL configure each Lambda function with a reserved concurrency or provisioned concurrency setting, or document the cold-start trade-off, so that cold-start latency expectations are explicitly addressed.

10.5 WHEN the SAM template is deployed, THE SYSTEM SHALL pass the Cognito User Pool ID and Client ID to each Lambda function as environment variables rather than hard-coding them in the function source code.

---

### Requirement 11: Non-Functional — Lambda Cold Start Awareness

**User Story:** As a system operator, I want the Lambda configuration and Java runtime choices to minimise cold-start latency so that API response times remain acceptable for end users.

#### Acceptance Criteria

11.1 WHEN a Lambda execution environment is initialised from cold, THE SYSTEM SHALL complete the initialisation phase in under 10 seconds so that the first request to a cold instance does not time out under the configured API Gateway timeout.

11.2 WHEN the SAM template is deployed, THE SYSTEM SHALL configure each Lambda function with a memory allocation of at least 512 MB to reduce JVM initialisation time during cold starts.

11.3 WHERE provisioned concurrency is not enabled, THE SYSTEM SHALL use a dependency injection approach or static initialisation to load the AWS SDK Cognito client once per Lambda execution environment rather than per request.

---

### Requirement 12: Out of Scope

**User Story:** As a product owner, I want the boundaries of this version clearly documented so that the team does not inadvertently implement features planned for a future release.

#### Acceptance Criteria

12.1 THE SYSTEM SHALL NOT implement email verification, password reset flows, or social (federated) login in this version.

12.2 THE SYSTEM SHALL NOT expose any endpoint or mechanism for a user to change their password through this API.
