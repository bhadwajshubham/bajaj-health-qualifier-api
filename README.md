# Bajaj Health Qualifier API - Production Grade (2026)

**Official Submission for Chitkara University Qualifier**

This is a high-performance REST API engineered for stability, security, and strict adherence to the qualifier specifications.

## 🚀 Key Features

1.  **Stable AI Architecture (2026 Standards):**
    * **Primary:** `gemini-2.5-flash` (High throughput, Stable GA).
    * **Fallback:** `gemini-2.5-pro` (Reasoning engine).
    * **Fail-safe:** Graceful "Unavailable" response if upstream AI providers fail.

2.  **Security Hardening:**
    * **Helmet.js:** Protection against common HTTP vulnerabilities.
    * **Rate Limiting:** DDoS protection (100 req/15min).
    * **Input Validation:** Strict type checking and single-key enforcement.

3.  **Optimized Algorithms:**
    * **Fibonacci:** Iterative O(N) solution to prevent stack overflow.
    * **Prime:** O(sqrt N) primality test.
    * **Math:** Euclidean algorithm for GCD/HCF.

## 🛠️ Usage

**Base URL:** `[Your-Render-URL]`

### 1. Health Check
`GET /health`
```json
{
  "is_success": true,
  "official_email": "your.email@chitkara.edu.in"
}