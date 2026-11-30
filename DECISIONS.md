# Decisions

## 1. Use `net/http` instead of Gin

- **Decision:** I will build applytrack with the standard library net/http instead of a framework.
- **Alternatives:** Gin, which I used at my internship.
- **Why this:** Instead of relying on Gin's abstractions like `*gin.Context`, `c.Next()`, and `c.ShouldBindJSON`, I want to implement these mechanisms manually with `net/http` to understand how HTTP request handling, middleware chaining, and JSON parsing work under the hood. 
- **Cost:** Writing manual boilerplate for JSON decoding/encoding (`json.NewDecoder`/`NewEncoder`), input validation, and custom response helpers instead of using Gin's built-in methods like `c.ShouldBindJSON()` and `c.JSON()`, as well as manually wrapping handlers for route groups and middleware (even though Go 1.22+ `ServeMux` now handles method and path-parameter routing natively).
