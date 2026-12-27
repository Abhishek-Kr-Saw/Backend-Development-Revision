# Day 01 – Web & Backend Fundamentals

**Learning Goal:** Understand how the frontend, backend, database and web communication work together.

**Project Reference:** SyncSpace (React + Node.js + Express + MongoDB)

---

## 1. Client-Server Architecture

### What is Client-Server Architecture?

It is a communication model in which a client sends requests to a server, and the server processes those requests and returns responses.

### Main Components

**1. Client (Frontend)**
- Provides the user interface.
- Collects user input.
- Sends HTTP requests to the backend.
- Receives responses and updates the UI.
- Example: React.

**2. Server (Backend)**
- Receives and processes client requests.
- Implements business logic.
- Performs authentication and authorization.
- Communicates with the database.
- Sends responses to the client.
- Example: Node.js + Express.

**3. Database**
- Stores and manages application data.
- Performs CRUD operations.
- Example: MongoDB.

### Three-Tier Architecture

1. Presentation Layer → React
2. Application Layer → Node.js + Express
3. Data Layer → MongoDB

**Remember:** React asks → Express decides → MongoDB stores.

### Important Concepts
- Client-server communication
- Frontend vs backend responsibilities
- Business logic
- CRUD operations
- Three-tier architecture

---

## 2. DNS, IP Addresses and Ports

### DNS (Domain Name System)

DNS translates human-readable domain names into IP addresses.

Example:

`syncspace.com → IP address`

Why is DNS needed?
- Humans remember domain names more easily than IP addresses.
- Computers use IP addresses to communicate over networks.

### DNS Resolution (Simplified)

1. Browser/OS checks its DNS cache.
2. If unavailable, it queries a DNS resolver.
3. The resolver finds the appropriate DNS records.
4. The IP address is returned to the client.
5. The browser can connect to the server.

**Important:** DNS resolves domain names. It does not return website content.

### IP Address

An IP address identifies a network interface so devices can communicate over a network.

Types:

- IPv4: 32-bit address.
- IPv6: 128-bit address.
- Public IP: Used for communication over the public internet.
- Private IP: Used within private networks.

Example IPv4:

`192.168.1.10`

Private IP addresses are not directly reachable from the public internet.

### Ports

A port identifies a particular service or application on a machine.

Examples:

| Service | Default/Common Port |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |
| Vite | 5173 |
| Express | 3000 |
| MongoDB | 27017 |

Important points:
- Port range: 0–65535.
- Multiple applications can run on the same machine using different ports.
- Two applications generally cannot listen on the same IP/port/protocol combination simultaneously.
- `EADDRINUSE` commonly indicates that a port is already occupied.

### URL Structure

Example:

`https://syncspace.com:3000/api/projects`

| Part | Meaning |
|---|---|
| https | Protocol |
| syncspace.com | Domain name |
| 3000 | Port |
| /api/projects | URL path |

---

## 3. HTTP vs HTTPS

### HTTP (Hypertext Transfer Protocol)

HTTP is an application-layer protocol used for communication between clients and servers.

Problem:
- HTTP does not encrypt communication.
- Intercepted traffic may expose sensitive information.

### HTTPS

HTTPS is HTTP secured using TLS (Transport Layer Security).

It provides three important security properties:

1. **Confidentiality:** Protects data from being read by unauthorized parties during transmission.
2. **Integrity:** Helps detect unauthorized modification of transmitted data.
3. **Authentication:** Helps verify the server's identity.

### HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Encryption | No TLS encryption | TLS encryption |
| Security | Less secure | More secure |
| Default Port | 80 | 443 |
| Certificate | Not required for HTTP | Uses TLS certificate |

### TLS Handshake

Before exchanging protected application data, the browser and server establish a secure connection.

Simplified process:

1. Client sends ClientHello with supported TLS versions and security options.
2. Server responds with selected security parameters.
3. Server provides its digital certificate.
4. Browser validates the certificate and server identity.
5. Both parties establish shared encryption keys.
6. Handshake completes and encrypted communication begins.

### Digital Certificate

The certificate helps the browser verify the identity of the server.

The browser checks:
- Certificate issuer and trust chain.
- Certificate validity.
- Domain name matching.

### Important Security Distinction

HTTPS protects communication in transit.

It does NOT automatically provide:
- User authentication.
- Resource authorization.
- Password hashing.
- Database access control.

**Remember:**
- HTTPS → Transport Security.
- Authentication → Who are you?
- Authorization → What are you allowed to access?

---

## 4. Request-Response Lifecycle

### What Happens When a User Clicks Login?

Consider a SyncSpace login operation.

1. User enters email and password.
2. React collects the input.
3. React sends an HTTP request to Express.
4. Express receives and validates the request.
5. Backend retrieves the user's record from MongoDB.
6. Backend compares the submitted password with the stored password hash using a library such as bcrypt.
7. Backend generates an appropriate response.
8. React receives the response and updates the UI.

### Request-Response Flow

`Client → Backend → Database → Backend → Client`

### HTTP Request Structure

An HTTP request generally contains:

**1. HTTP Method**

Defines the action to perform.

**2. URL**

Identifies the endpoint or resource.

**3. Headers**

Contain additional request information.

**4. Body**

Contains data sent to the server, when applicable.

Example:

```http
POST /api/auth/login HTTP/1.1
Host: api.syncspace.com
Content-Type: application/json

{
  "email": "user@gmail.com",
  "password": "mypassword"
}
```

### HTTP Response Structure

An HTTP response generally contains:

1. Status code
2. Headers
3. Response body (when applicable)

Express example:

```javascript
res.status(200).json({
    message: "Login successful"
});
```

### Fetch API

Used by frontend JavaScript to make HTTP requests.

```javascript
const response = await fetch("/api/users");
```

This sends the request and receives an HTTP Response object.

To read JSON data:

```javascript
const data = await response.json();
```

To check the result:

```javascript
if (response.ok) {
    // Handle successful response
} else {
    // Handle HTTP error response
}
```

### Important Fetch Concepts

- `fetch()` returns a Promise.
- `response.json()` parses the response body as JSON.
- `response.ok` is true for HTTP status codes 200–299.
- `response.status` returns the actual HTTP status code.
- Fetch does not automatically reject its Promise for HTTP errors such as 401, 404 or 500.
- Network-level failures can cause fetch to reject.

---

## 5. HTTP Methods and Status Codes

### HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | GET /api/projects |
| POST | Create a resource | POST /api/projects |
| PUT | Replace a resource | PUT /api/projects/123 |
| PATCH | Partially update a resource | PATCH /api/projects/123 |
| DELETE | Delete a resource | DELETE /api/projects/123 |

### PUT vs PATCH

**PUT**
- Generally replaces the entire resource.
- Used when the client wants to replace a resource representation.

**PATCH**
- Updates only selected fields.
- Used for partial updates.

Example:

```http
PATCH /api/projects/123
Content-Type: application/json

{
  "description": "Updated description"
}
```

### Idempotency

An operation is idempotent if repeating the same request has the same intended effect on the server as performing it once.

| Method | Generally Idempotent? |
|---|---|
| GET | Yes |
| POST | No |
| PUT | Yes |
| PATCH | Depends on implementation |
| DELETE | Yes |

Example:
- Repeating a POST request may create duplicate resources.
- Repeating the same PUT request generally produces the same final resource state.
- Repeating a PATCH that sets a field to a fixed value can be idempotent.

### HTTP Status Code Categories

| Category | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client Error |
| 5xx | Server Error |

### Important Status Codes

| Code | Meaning | Use Case |
|---|---|---|
| 200 | OK | Successful request |
| 201 | Created | Resource created |
| 204 | No Content | Successful operation without response body |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated but lacks permission |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Resource/state conflict |
| 500 | Internal Server Error | Unexpected server error |
| 503 | Service Unavailable | Server temporarily unavailable |

### 401 vs 403 vs 404

- 401 → Authentication problem.
- 403 → Authorization problem.
- 404 → Resource not found.

Note: Applications may deliberately return 404 for private resources to avoid revealing their existence.

---

## 6. Headers, Body, Query Parameters and Route Parameters

### HTTP Headers

Headers carry additional information about an HTTP request or response.

Important headers:

**Content-Type**

Describes the format of the request body.

```http
Content-Type: application/json
```

**Accept**

Specifies the response format the client prefers.

```http
Accept: application/json
```

**Authorization**

Carries authentication credentials, such as a bearer token.

```http
Authorization: Bearer <access_token>
```

### Request Body

Contains data sent to the backend.

Example:

```json
{
  "name": "SyncSpace",
  "description": "Collaboration application"
}
```

In Express:

```javascript
req.body
```

### Route Parameters

Used to identify a particular resource.

Example:

`GET /api/projects/123`

Express route:

```javascript
app.get("/api/projects/:projectId", (req, res) => {
    console.log(req.params.projectId);
});
```

Access using:

```javascript
req.params
```

### Query Parameters

Generally used for filtering, sorting, searching and pagination.

Example:

`GET /api/projects?status=active&page=2`

Express:

```javascript
req.query.status
req.query.page
```

### Express Request Properties

| Property | Purpose |
|---|---|
| req.params | Route parameters |
| req.query | Query parameters |
| req.body | Request body |
| req.headers | Request headers |

### Practical Example

URL:

`GET /api/projects/123/tasks?status=completed&page=2`

Assuming the Express route is:

`/api/projects/:projectId/tasks`

- Route parameter: `projectId = 123`
- Query parameter: `status = completed`
- Query parameter: `page = 2`
- Fixed URL path segment: `tasks`

Query parameter values are generally strings by default.

**Important:** A GET request generally does not use a request body.

---

## 7. REST API Principles

### What is REST?

REST (Representational State Transfer) is an architectural style for designing network-based APIs.

### REST API Naming Convention

REST APIs generally use nouns to represent resources rather than action-based URLs.

Preferred:

```http
GET    /api/projects
POST   /api/projects
GET    /api/projects/123
PUT    /api/projects/123
PATCH  /api/projects/123
DELETE /api/projects/123
```

Avoid action-based naming such as:

```http
POST /api/createProject
GET  /api/getProjects
```

### Resource-Based Routing

The HTTP method describes the action, while the URL identifies the resource.

Example:

`GET /api/projects/123/tasks`

Represents retrieving tasks belonging to project 123.

This is called nested resource routing.

### REST Statelessness

Statelessness means the server does not rely on previous requests to understand the current request.

Each request should contain sufficient information for the server to process it independently.

Example:

1. User logs in and receives an access token.
2. Frontend sends the token with subsequent protected API requests.
3. Backend validates the token.
4. Backend identifies the user and processes the request.

Example:

```http
GET /api/projects
Authorization: Bearer <access_token>
```

Important:
- Statelessness does not mean the server cannot use a database.
- The server can store user data and other application information.
- Statelessness means it does not depend on stored client-session context between requests.

---

## 8. Authentication, Authorization and API Security

### Authentication

Verifies the identity of the user.

Question: Who are you?

Examples:
- Email and password verification.
- JWT validation.
- Session authentication.

### Authorization

Determines whether an authenticated user has permission to access a particular resource.

Question: What are you allowed to access?

Example:

User A should not access User B's private project.

### JWT Authentication Flow

1. User submits login credentials.
2. Backend verifies the credentials.
3. Backend generates an access token.
4. Frontend sends the token with subsequent API requests.
5. Backend validates the token.
6. Backend identifies the user.

### Resource Ownership Validation

A valid JWT does not automatically grant permission to access every resource.

The backend must check resource ownership.

Example:

```javascript
const project = await Project.findOne({
    _id: req.params.projectId,
    userId: req.user.id
});
```

### Broken Object Level Authorization (BOLA)

BOLA occurs when a backend fails to check whether the authenticated user has permission to access a requested object.

Example:
- User A has a valid JWT.
- User A requests User B's project.
- Backend validates the JWT but does not check project ownership.
- User A may access User B's project.

**Important Security Distinction:**

| Concept | Responsibility |
|---|---|
| HTTPS | Protects communication in transit |
| Authentication | Verifies user identity |
| Authorization | Checks permissions |
| Resource ownership | Ensures access to permitted resources |

---

# Interview Revision Questions (No Answers)

Use these questions to test your understanding without looking at the notes.

## Section 1: Client-Server Architecture

1. What is client-server architecture?
2. What are the responsibilities of frontend, backend and database?
3. Explain three-tier architecture.
4. What happens if the backend server goes down?
5. Why should the frontend not communicate directly with the database?

## Section 2: DNS, IP and Ports

6. What is DNS and why do we need it?
7. Explain the DNS resolution process.
8. What is the difference between IPv4 and IPv6?
9. What is the difference between public and private IP addresses?
10. What is a port number?
11. Why do we use different ports for different applications?
12. What happens if two applications try to listen on the same port?
13. Explain the following URL:

`https://syncspace.com:3000/api/projects`

## Section 3: HTTP and HTTPS

14. What is HTTP?
15. What is the difference between HTTP and HTTPS?
16. What is TLS?
17. Explain the TLS handshake process.
18. What is the purpose of a digital certificate?
19. What are confidentiality, integrity and authentication in HTTPS?
20. If the frontend uses HTTPS but the backend API uses HTTP, is the API communication encrypted?
21. Does HTTPS provide application-level authorization?

## Section 4: Request-Response Lifecycle

22. Explain the complete request-response lifecycle of a login operation.
23. What are the components of an HTTP request?
24. What are the components of an HTTP response?
25. What is the difference between `fetch()` and `response.json()`?
26. What is the purpose of `response.ok`?
27. Does fetch throw an error for HTTP 401 or 404 responses?
28. What happens after the backend sends a successful login response?

## Section 5: HTTP Methods and Status Codes

29. Explain GET, POST, PUT, PATCH and DELETE.
30. What is the difference between PUT and PATCH?
31. What is idempotency?
32. Which HTTP methods are generally idempotent?
33. Can PATCH be idempotent?
34. Why might duplicate POST requests create duplicate resources?
35. What is the difference between 200 and 201?
36. What is the difference between 401, 403 and 404?
37. When should the backend return 500?

## Section 6: Headers and Parameters

38. What are HTTP headers?
39. What is the difference between Content-Type and Accept?
40. What is the purpose of the Authorization header?
41. What is the purpose of the request body?
42. What is the difference between route parameters and query parameters?
43. How do you access route parameters in Express?
44. How do you access query parameters in Express?
45. What is the purpose of `req.body`?

## Section 7: REST API Principles

46. What is REST?
47. Why do REST APIs generally use nouns instead of verbs in URLs?
48. What is resource-based routing?
49. What is nested resource routing?
50. What does statelessness mean in REST?
51. Why should authentication information be sent with subsequent protected requests?
52. Can a stateless backend use MongoDB?

## Section 8: Security and Practical Scenarios

53. What is the difference between authentication and authorization?
54. What is JWT and why is it used?
55. Does a valid JWT mean a user can access every resource?
56. How should the backend verify project ownership?
57. What is BOLA?
58. Why is checking only JWT validity insufficient for resource protection?
59. Can HTTPS prevent unauthorized access to another user's project?
60. How would you secure a SyncSpace project API?

---

# Practical Revision Checklist

- [ ] Explain client-server architecture without notes.
- [ ] Draw the three-tier architecture of SyncSpace.
- [ ] Explain DNS resolution.
- [ ] Understand IP addresses and ports.
- [ ] Explain HTTP vs HTTPS.
- [ ] Explain the TLS handshake.
- [ ] Describe the login request-response lifecycle.
- [ ] Write a basic fetch request.
- [ ] Explain `response.ok` and `response.json()`.
- [ ] Understand GET, POST, PUT, PATCH and DELETE.
- [ ] Understand HTTP status code categories.
- [ ] Differentiate 401, 403 and 404.
- [ ] Explain Content-Type, Accept and Authorization.
- [ ] Differentiate `req.params`, `req.query` and `req.body`.
- [ ] Design RESTful endpoints.
- [ ] Explain REST statelessness.
- [ ] Differentiate authentication and authorization.
- [ ] Explain JWT validation and resource ownership.
- [ ] Understand BOLA and how to prevent it.

---

## Day 1 – Final Learning Goal

By the end of this revision, I should be able to explain how a browser communicates with a backend, how HTTP requests and responses work, how APIs are designed, and how backend applications protect user resources.

**Next:** Day 2 – JavaScript for Backend Development.