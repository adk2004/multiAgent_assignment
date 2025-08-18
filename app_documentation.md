# Documentation for `app.js`

## Overview

The `app.js` file is a crucial part of setting up an Express.js application. It configures various middleware that are essential for handling requests, managing security, and parsing data. This document provides an overview of the middleware used in the application and their configurations.

## Middleware Configuration

### 1. CORS (Cross-Origin Resource Sharing)

```javascript
app.use(
  cors({
    origin: process.env.CORS_ORIGIN,
    credentials: true,
  })
);
```

- **Purpose**: Allows the server to specify who can access its resources and how.
- **Configuration**:
  - `origin`: Specifies the origin that is allowed to access the resources. It is set using an environment variable `CORS_ORIGIN`.
  - `credentials`: Indicates whether the request can include user credentials like cookies.

### 2. Passport Initialization

```javascript
app.use(passport.initialize());
```

- **Purpose**: Initializes Passport, a middleware for authentication in Node.js applications.
- **Usage**: This is necessary to use Passport for handling authentication strategies.

### 3. JSON Parsing

```javascript
app.use(express.json({ limit: "20kb" }));
```

- **Purpose**: Parses incoming requests with JSON payloads.
- **Configuration**:
  - `limit`: Sets the maximum size of the JSON payload to 20kb.

### 4. URL Encoding

```javascript
app.use(urlencoded({ extended: true, limit: "16kb" }));
```

- **Purpose**: Parses incoming requests with URL-encoded payloads.
- **Configuration**:
  - `extended`: Allows for rich objects and arrays to be encoded into the URL-encoded format.
  - `limit`: Sets the maximum size of the URL-encoded payload to 16kb.

### 5. Static Files

```javascript
app.use(express.static("public"));
```

- **Purpose**: Serves static files such as images, CSS files, and JavaScript files.
- **Directory**: The `public` directory is used to serve these files.

### 6. Cookie Parsing

```javascript
app.use(cookieParser());
```

- **Purpose**: Parses cookies attached to the client request object.

## Conclusion

The `app.js` file is configured to handle various aspects of request processing and security. By using these middleware, the application can efficiently manage data parsing, authentication, and resource sharing.