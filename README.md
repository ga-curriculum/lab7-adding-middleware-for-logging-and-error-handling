## Lab: Adding Middleware for Logging and Error Handling

### Overview

In this lab, you will enhance an existing Express.js application by adding custom middleware for **request logging** and **centralized error handling**. Middleware is a core concept in Express and is essential for building maintainable, debuggable, and production-ready back-end applications.

---

## Learning Objectives

By the end of this lab, you will be able to:

* Explain what middleware is and how it works in Express
* Create custom middleware to log incoming HTTP requests
* Implement centralized error-handling middleware
* Properly handle and forward errors using `next()`
* Test middleware behavior using a browser or API client (Postman / curl)

---

## Prerequisites

* Basic knowledge of Node.js and Express
* An existing Express application with at least a few routes
* Node.js (v18+) and npm installed

> **Starter App Assumption:**
> Your app already has:
>
> * `express` installed
> * An `app.js` or `server.js` file
> * At least one working route (e.g., `GET /api/health`)

---

## Lab Tasks

### Task 1: Review the Existing Express App

1. Open your existing Express project.
2. Locate the main entry file (`app.js` or `server.js`).
3. Identify:

   * Where `express()` is initialized
   * Where routes are registered
   * Where `app.listen()` is called

**Checkpoint:** You should understand the request flow from client → route → response.

---

### Task 2: Create Request Logging Middleware

You will create a custom middleware function that logs:

* HTTP method
* Request URL
* Timestamp

#### Steps

1. Create a new folder called `middleware` (if it doesn’t already exist).
2. Inside it, create a file named `logger.js`.
3. Implement a middleware function that:

   * Logs the request method and URL
   * Logs the current date/time
   * Calls `next()` to continue the request lifecycle

#### Example Output

```
[2026-01-21T14:32:10.123Z] GET /api/health
```

4. Export the middleware function.
5. Import and register the middleware **before your routes** using `app.use()`.

**Checkpoint:** Every incoming request should now be logged in the console.

---

### Task 3: Simulate an Error in a Route

To test error handling, you need a route that produces an error.

1. Create a new route (e.g., `GET /api/error`).
2. Inside the route handler, deliberately throw an error **or** pass an error to `next()`.

Examples of acceptable errors:

* Throwing a new `Error`
* Rejecting a Promise
* Calling `next(new Error('Something went wrong'))`

**Checkpoint:** Without error middleware, the server should crash or return an unformatted error.

---

### Task 4: Add Centralized Error-Handling Middleware

You will now add a global error handler.

#### Requirements

Your error-handling middleware must:

* Accept **four parameters**: `(err, req, res, next)`
* Log the error message to the console
* Return a JSON response with:

  * HTTP status code (default to 500)
  * Error message

#### Steps

1. Create a new file: `middleware/errorHandler.js`.
2. Implement the error-handling middleware.
3. Register it using `app.use()` **after all routes**.

#### Example JSON Response

```json
{
  "error": "Internal Server Error"
}
```

**Checkpoint:** Triggering `/api/error` should return a clean JSON error response instead of crashing the server.

---

### Task 5: Verify Middleware Order

Middleware order is critical in Express.

1. Confirm that:

   * Logger middleware runs **before** routes
   * Error-handling middleware runs **after** routes
2. Add console logs if needed to verify execution order.

**Checkpoint:** Requests should be logged even when they result in errors.

---

## Deliverables

By the end of the lab, your project should include:

* A request logging middleware
* A centralized error-handling middleware
* Middleware correctly registered in the Express app
* At least one route that demonstrates error handling

---

## Reflection Questions

Answer these questions in your lab notes or README:

1. Why must error-handling middleware be registered last?
2. What happens if `next()` is not called in middleware?
3. How does centralized error handling improve maintainability?

---

## Summary

In this lab, you practiced one of the most important Express skills: using middleware to handle cross-cutting concerns like logging and error management. These patterns are standard in professional back-end applications and will be reused throughout the course.

Great work!
