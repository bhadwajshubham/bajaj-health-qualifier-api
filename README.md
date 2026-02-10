# Bajaj Health Qualifier API - Production Grade Solution

**Developed for Chitkara University Qualifier 2026**

This solution goes beyond basic functional requirements to implement **Security**, **Performance Optimization**, and **Robust Error Handling**.

## 🚀 Key Differentiators (Why this submission is Best-in-Class)

### 1. 🛡️ Enterprise-Grade Security
* **Helmet.js**: Implemented to secure HTTP headers against well-known web vulnerabilities.
* **Rate Limiting**: Configured `express-rate-limit` to prevent DDoS/Brute Force attacks (100 req/15min).
* **Strict CORS**: Configured to ensure safe cross-origin resource sharing.
* **Payload Protection**: Limits JSON body size to 10kb to prevent server crashes via large payloads.

### 2. ⚡ Algorithm Optimization
* **HCF/GCD**: Uses the **Euclidean Algorithm** (O(log n)) instead of brute force.
* **Prime Check**: Uses **O(sqrt n)** optimization.
* **Fibonacci**: Iterative implementation (O(n)) to prevent recursion stack overflow.
* **AI Resilience**: Includes try-catch blocks for Gemini API to ensure the server *never* crashes even if AI fails.

### 3. ✅ Robust Validation
* Validates input types (e.g., rejects floats for prime checks).
* Handles boundary conditions (e.g., negative numbers, empty arrays).
* Returns strictly formatted JSON with correct HTTP Status Codes (400 vs 200).