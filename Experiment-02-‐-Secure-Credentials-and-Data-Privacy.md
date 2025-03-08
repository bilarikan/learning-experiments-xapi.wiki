# **Experiment 02 – Secure Credentials and Data Privacy**

## **Objective**  
This experiment explores how to secure xAPI credentials and enhance data privacy in learning analytics. It builds upon the first experiment by introducing a backend proxy to prevent credential exposure and implementing privacy-focused data handling.

---

## **Step 1: Identifying the Security Risk**

### **Initial Implementation (Vulnerable Approach)**
The original client-side implementation hardcoded xAPI credentials, making them accessible to anyone through browser DevTools.

#### **Example (Insecure Code)**  
```javascript
const apiKey = 'my_key';
const apiSecret = 'my_secret';
```

### **Problems with This Approach**
- **Exposure in Browser Tools**: Attackers can easily extract credentials from network requests.
- **OWASP Security Violations**: Violates principles of secure design and injection prevention.
- **Risk to Learning Record Store (LRS)**: Malicious actors could send falsified xAPI statements or exceed LRS quotas.

---

## **Step 2: Implementing a Secure Proxy**

### **Solution: Server-Side Proxy**
Instead of sending xAPI statements directly from the frontend, we introduce a backend proxy to handle authentication securely.

#### **Architecture**
```
[Frontend] → (HTTPS) → [Backend Proxy] → (HTTPS) → [LRS]
```

### **Implementation**
The backend proxy retrieves credentials securely from environment variables and forwards validated xAPI statements to the LRS.

#### **Backend Code (Node.js + Express)**  
**File: `server.js`**
```javascript
require('dotenv').config();
const express = require('express');
const fetch = require('node-fetch');
const app = express();

app.use(express.json());

const validateStatement = (req, res, next) => {
  if (!req.body?.actor?.mbox || !req.body?.verb?.id) {
    return res.status(400).json({ error: 'Invalid xAPI statement' });
  }
  next();
};

app.post('/proxy/xapi', validateStatement, async (req, res) => {
  const authHeader = 'Basic ' + Buffer.from(
    `${process.env.XAPI_KEY}:${process.env.XAPI_SECRET}`
  ).toString('base64');

  try {
    const response = await fetch(process.env.XAPI_ENDPOINT, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': authHeader,
        'X-Experience-API-Version': '1.0.3'
      },
      body: JSON.stringify(req.body)
    });
    res.status(response.status).json(await response.json());
  } catch (error) {
    res.status(500).json({ error: 'Proxy failed' });
  }
});

app.listen(3000, () => console.log('Proxy server running on port 3000'));
```

### **Key Security Measures**
- **Credentials removed from frontend**: Prevents exposure in browser DevTools.
- **Environment variables for secrets**: Stored in `.env` and excluded from Git.
- **Validation middleware**: Ensures only well-formed xAPI statements reach the LRS.
- **Error handling**: Manages network failures gracefully.

---

## **Step 3: Configuring Secure Credentials**

### **Environment Variables**
**File: `.env` (Excluded from Git)**
```bash
XAPI_KEY=my_key
XAPI_SECRET=my_secret
XAPI_ENDPOINT=https://your-lrs.com/xapi/statements
```

### **Why Use Environment Variables?**
- Prevents accidental credential leaks.
- Allows easy credential rotation without modifying code.

---

## **Step 4: Updating the Frontend**

### **Previous Approach** (Direct LRS Communication)
```javascript
fetch('https://lrs.com/xapi/statements', { /* Insecure */ });
```

### **New Approach** (Using Proxy)
#### **File: `script.js`**
```javascript
document.addEventListener('DOMContentLoaded', () => {
  const statement = { /* xAPI statement structure */ };

  fetch('/proxy/xapi', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(statement)
  })
  .then(response => response.json())
  .then(data => console.log('Success:', data))
  .catch(error => console.error('Error:', error));
});
```

### **Security Benefits**
- **No API keys in frontend code.**
- **Minimizes risk of unauthorized LRS access.**
- **Frontend only handles data collection, not authentication.**

---

## **Step 5: Enhancing Data Privacy**

### **Privacy Concern: Tracking Individual Users**
Traditional xAPI implementations track individual learners via email (`mbox`) or unique IDs, which raises compliance risks (GDPR, FERPA).

### **Solution: Persona-Based Pseudonymization**
Instead of using individual identifiers, this approach groups learners into **personas** to analyze aggregate behavior while maintaining privacy.

#### **Example: Persona-Based Actor**
```json
{
  "actor": {
    "objectType": "Group",
    "name": "New Customer Persona",
    "member": [
      {
        "name": "Persona: Engaged New User",
        "account": {
          "homePage": "https://your-domain.com/personas",
          "name": "engaged_new_user"
        }
      }
    ]
  }
}
```

### **Advantages**
**No PII (Personally Identifiable Information)**
**Compliant with privacy regulations**
**Aggregates data while preserving anonymity**

---

## **Final Considerations**

### **Deployment Best Practices**
1. **Credential Rotation**: Update API keys regularly to mitigate leaks.
2. **Logging & Monitoring**: Track proxy requests for unusual activity (without storing sensitive data).
3. **HTTPS Enforcement**: Ensure secure communication at all times.

By following this approach, xAPI integrations can be both **secure and privacy-compliant**, improving the reliability and trustworthiness of learning data analytics.
