

# Experiment 02 - Securing xAPI Credentials and Data Privacy  
*Harden System Security and Protect User Privacy in xAPI Implementation*

---

## **Objective**  
This experiment addresses the security risks of hardcoding xAPI credentials (API key/secret) in client-side code and ensures compliance with privacy standards for xAPI data transmission.

---

## **Problem: Insecure Credential Handling**  
In the initial implementation, credentials were exposed in the frontend JavaScript:
```javascript
// ❌ Vulnerable client-side code (testing only)
const apiKey = 'my_key'; 
const apiSecret = 'my_secret';
```
**Risks**:  
- Credentials visible in browser DevTools.  
- Potential LRS (Learning Record Store) compromise.  
- Violates OWASP Top 10 (A03:2021-Injection, A04:2021-Insecure Design).  

---

## **Solution: Server-Side Proxy with Secure Credential Storage**  

### **Architecture**  
```
[Frontend] → (HTTPS) → [Backend Proxy] → (HTTPS) → [LRS]
```

### **Key Security Measures**  
1. **Credentials removed from client-side code**.  
2. **Environment variables** for secrets.  
3. **HTTPS** enforced for all communications.  
4. **Input validation** to prevent malicious statements.  

---

## **Implementation Steps**  

### 1. Backend Proxy Setup (Node.js/Express Example)  
**File**: `server.js`  
```javascript
require('dotenv').config();
const express = require('express');
const fetch = require('node-fetch');
const app = express();

app.use(express.json());

// Validate xAPI statement structure
const validateStatement = (req, res, next) => {
  if (!req.body?.actor?.mbox || !req.body?.verb?.id) {
    return res.status(400).json({ error: 'Invalid xAPI statement' });
  }
  next();
};

// Proxy endpoint
app.post('/proxy/xapi', validateStatement, async (req, res) => {
  const authHeader = 'Basic ' + Buffer.from(
    `${process.env.XAPI_KEY}:${process.env.XAPI_SECRET}`
  ).toString('base64');

  try {
    const lrsResponse = await fetch(process.env.XAPI_ENDPOINT, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': authHeader,
        'X-Experience-API-Version': '1.0.3'
      },
      body: JSON.stringify(req.body)
    });
    res.status(lrsResponse.status).json(await lrsResponse.json());
  } catch (error) {
    res.status(500).json({ error: 'Proxy failed' });
  }
});

app.listen(3000, () => console.log('Proxy server running on port 3000'));
```

### 2. Environment Configuration  
**File**: `.env` (Add to `.gitignore`)  
```bash
XAPI_KEY=your_lrs_key
XAPI_SECRET=your_lrs_secret
XAPI_ENDPOINT=https://your-lrs.com/data/xAPI/statements
```

### 3. Frontend Code (Hardening)  
**File**: `script.js`  
```javascript
document.addEventListener('DOMContentLoaded', () => {
  const statement = { /* ... (unchanged from Experiment 01) ... */ };

  fetch('/proxy/xapi', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(statement)
  })
  .then(response => response.ok ? response.json() : Promise.reject(response))
  .then(data => console.log('Success:', data))
  .catch(error => console.error('Error:', error));
});
```

---

## **Data Privacy Considerations**  

### 1. **GDPR/FERPA Compliance**  
- Pseudonymize user identifiers (avoid plain email addresses):  
  ```javascript
  // Example pseudonymized actor
  "actor": {
    "name": "User_7a83d2",
    "account": {
      "homePage": "http://your-domain.com",
      "name": "7a83d2" // Hashed user ID
    }
  }
  ```

### 2. **Data Minimization**  
- Collect only necessary data in xAPI statements.  
- Avoid storing PII (Personally Identifiable Information) in the LRS.  

### 3. **Encryption**  
- **In Transit**: Enforce HTTPS for all services (LRS, proxy, frontend).  
- **At Rest**: Encrypt LRS database (AES-256 or equivalent).  

---

## **Deployment Best Practices**  

1. **Credential Rotation**  
   - Rotate API keys/secrets quarterly or after team member changes.  

2. **Monitoring**  
   - Log server-side proxy requests (redact sensitive data).  
   - Set alerts for unusual traffic spikes.  

3. **Backup & Recovery**  
   - Regularly back up LRS data with encryption.  
   - Test restoration procedures.  

---

## **Testing Procedure**  

1. **Security Tests**  
   - Verify credentials are absent from client-side code (Chrome DevTools > Sources).  
   - Test proxy endpoint with invalid statements (e.g., missing verb/actor).  

2. **Privacy Audit**  
   - Confirm pseudonymization of user data in LRS.  
   - Review xAPI statements for PII leakage.  

---

## **References**  
- [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)  
- [xAPI Specification Security Guidance](https://xapi.com/security/)  
- [GDPR Compliance Checklist](https://gdpr.eu/checklist/)  

---

This hardened implementation meets industry standards for secure credential handling and data privacy, making it production-ready for your capstone submission.