# Lesson: API Keys, Authentication, and Secure Configuration

## 1. What is an API Key?

An **API key** is a unique secret string used to identify and authenticate an application when it accesses an API.

Think of an API key like a password for your application.

For example, suppose you build a chatbot application using an AI API.

Your application sends a request to an AI provider:

```http
POST https://api.example.com/v1/chat
```

The AI provider needs to know:

- Which application is making this request?
- Is the application authorized to use this API?
- Which account should be charged for API usage?

Your API key helps the provider identify and authorize your application.

Example API key (fake):

```text
sk-test-123456789abcdef
```

**Important:** An API key is a secret credential. Anyone who gets access to it might be able to use your API account.

---

## 2. Why do AI Providers Require API Keys?

AI providers require API keys for several reasons.

### 1. Authentication

The provider identifies which application or account is making the request.

### 2. Usage Tracking

The provider tracks how many API requests your application makes.

For example:

- 100 API requests
- 500 API requests
- 10,000 API requests

### 3. Billing

Many AI APIs charge based on usage, such as input and output tokens.

The API key helps associate usage with your account.

### 4. Access Control

Providers can restrict or revoke API keys if necessary.

### 5. Security

If a key is leaked or misused, the provider can revoke it without necessarily disabling your entire account.

### Example

Without an API key:

```text
Your Application
       |
       v
   AI Provider
       |
       v
  Unauthorized
```

With a valid API key:

```text
Your Application
       |
       | API Request + API Key
       v
   AI Provider
       |
       | Validate API Key
       v
   AI Response
```

---

## 3. How API Authentication Works

API authentication is the process of verifying the identity or credentials of an application or user before allowing access to an API.

### API Authentication Flow

```text
React Frontend
      |
      | User enters a message
      v
Spring Boot Backend
      |
      | Retrieves API key securely
      v
AI Provider
      |
      | Validates API key
      v
AI Response
      |
      v
Spring Boot Backend
      |
      v
React Frontend
```

### Step-by-step explanation

1. The user enters a message in React.
2. React sends the message to Spring Boot.
3. Spring Boot retrieves the AI API key from secure configuration.
4. Spring Boot sends the request to the AI provider with the API key.
5. The AI provider validates the API key.
6. If valid, the provider processes the request.
7. The AI provider sends a response to Spring Boot.
8. Spring Boot returns the response to React.

**Remember:** React communicates with your backend. Your backend communicates with the AI provider.

This is the recommended architecture for an application using a secret AI API key.

---

## 4. Bearer Token Authentication

**Bearer authentication** is an authentication method in which a secret token is sent in the HTTP request header.

The word *Bearer* means:

"Whoever possesses this token can use it, subject to the permissions associated with it."

### Standard format

```http
Authorization: Bearer YOUR_API_KEY
```

### Example

Suppose your API key is:

```text
sk-test-123456789
```

Your application sends an HTTP request:

```http
POST https://api.example.com/v1/chat

Authorization: Bearer sk-test-123456789
Content-Type: application/json
```

Request body:

```json
{
  "message": "Explain Java"
}
```

### Explanation

- `Authorization` is the HTTP header.
- `Bearer` specifies the authentication scheme.
- `sk-test-123456789` is the API key.
- `Content-Type` tells the server that the request body contains JSON.

The server reads the Authorization header and validates the token.

### How Bearer Authentication Works

1. Client sends a request with a Bearer token.
2. Server extracts the token.
3. Server validates the token.
4. Valid token → request is authorized.
5. Invalid token → request is rejected.

Example of a rejected response:

```http
HTTP/1.1 401 Unauthorized
```

**Important interview point:**

Bearer authentication is commonly used for API authentication. Because possession of the token is sufficient to use it, always protect it and send it over HTTPS.

---

## 5. How to Generate and Configure an API Key

Most AI providers allow developers to generate API keys through their developer dashboards.

### Popular AI Providers

- OpenAI: https://platform.openai.com/api-keys
- Google AI Studio: https://aistudio.google.com/apikey
- Anthropic: https://console.anthropic.com/

### General process

1. Create an account with the AI provider.
2. Open the API keys section.
3. Click **Create API Key**.
4. Give your key a name, if required.
5. Generate the key.
6. Copy the key and store it securely.

Example:

```text
sk-proj-xxxxxxxxxxxxxxxx
```

**Security warning:** Some providers show the complete key only once. Save it securely when it is generated.

### Configure the API Key

Suppose you are developing a Java Spring Boot application.

You should configure the key in your backend environment rather than writing it directly into Java code.

For example, create an environment variable:

```text
OPENAI_API_KEY=your_secret_api_key
```

Spring Boot can read this variable and use it when making requests to the AI provider.

---

## 6. How to Store API Keys Securely

API keys should be stored in a secure location where unauthorized users cannot access them.

### Comparison of Storage Methods

| Storage Method | Security |
|---|---|
| Directly in Java code | Unsafe |
| Directly in React code | Unsafe |
| GitHub repository | Unsafe |
| Local environment variables | Better |
| Secret manager | Recommended |

### Recommended Storage Methods

#### A. Environment Variables

Store API keys outside your source code.

Example:

```text
OPENAI_API_KEY=sk-your-secret-key
```

Your application reads the value when it starts.

#### B. Secret Management Services

For production applications, you can use dedicated secret management tools:

- AWS Secrets Manager
- Azure Key Vault
- Google Secret Manager

These services help securely store and manage credentials.

### Important Security Practices

1. Never hardcode API keys in source code.
2. Never upload API keys to GitHub.
3. Never share API keys in screenshots or messages.
4. Use HTTPS when sending API requests.
5. Restrict API key permissions when the provider supports it.
6. Rotate or revoke keys if they are exposed.
7. Never print API keys in application logs.

---

## 7. Why API Keys Should Never Be Exposed in React/Frontend Code

This is one of the most important concepts for a Java Full Stack developer.

Let's understand it with an example.

### Incorrect Implementation

Suppose you create a React application and write:

```javascript
const API_KEY = "sk-secret-123456";
```

Then you make an API request:

```javascript
fetch("https://api.example.com/v1/chat", {
  method: "POST",

  headers: {
    "Authorization": `Bearer ${API_KEY}`,
    "Content-Type": "application/json"
  },

  body: JSON.stringify({
    message: "Hello AI"
  })
});
```

### What is the problem?

React is frontend code. It runs inside the user's browser.

Users can inspect frontend code through:

- Browser Developer Tools.
- Network requests.
- JavaScript bundles.
- Source maps, if available.

Therefore, your API key can potentially be discovered by anyone using your application.

### Correct Architecture

**Incorrect approach:**

```text
React Frontend
      |
      | Contains secret API key
      v
AI Provider
```

Problem: The API key is exposed to browser users.

**Correct approach:**

```text
React Frontend
      |
      | Sends user message only
      v
Spring Boot Backend
      |
      | Stores and uses secret API key
      v
AI Provider
```

### Example of the Correct Implementation

#### React Frontend

```javascript
async function sendMessage(message) {

  const response = await fetch(
    "http://localhost:8080/api/chat",
    {
      method: "POST",

      headers: {
        "Content-Type": "application/json"
      },

      body: JSON.stringify({
        message: message
      })
    }
  );

  const data = await response.json();

  return data;
}
```

Notice that there is no AI API key in React.

#### Spring Boot Backend

Spring Boot receives the message, adds the secret API key to the request sent to the AI provider, and returns the result to React.

This keeps your provider credential on the server.

### Interview Answer

**Q: Why should we never expose API keys in React?**

We should never expose API keys in React because frontend code is accessible to browser users. Instead, we store API keys securely on the backend and make external API calls through Spring Boot.

---

## 8. Environment Variables and Spring Boot Configuration

Now let's understand how Spring Boot securely accesses an API key.

### A. What are Environment Variables?

An **environment variable** is a value stored outside your application's source code that your application can access when it runs.

For example:

```text
OPENAI_API_KEY=sk-secret-123456
```

Here:

- `OPENAI_API_KEY` is the variable name.
- `sk-secret-123456` is the variable value.

Instead of writing the API key directly in Java code, we store it in the environment.

### B. Configure an Environment Variable

On Windows PowerShell, you can temporarily set an environment variable:

```powershell
$env:OPENAI_API_KEY="your_secret_api_key"
```

On Linux or macOS:

```bash
export OPENAI_API_KEY="your_secret_api_key"
```

These commands set the variable for the current terminal session.

### C. Access Environment Variables in Spring Boot

Suppose you have a Spring Boot project.

Open:

`src/main/resources/application.properties`

Add:

```properties
spring.application.name=AI-Chatbot

ai.api.key=${OPENAI_API_KEY}
```

### Explanation

- `ai.api.key` is a Spring Boot configuration property.
- `${OPENAI_API_KEY}` tells Spring Boot to retrieve the value from the environment variable named `OPENAI_API_KEY`.

Spring Boot automatically resolves this configuration when the application starts.

### D. Read the API Key in Java

You can access the configuration using `@Value`.

```java
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

@Service
public class AIService {

    @Value("${ai.api.key}")
    private String apiKey;

    public void displayKeyStatus() {

        if (apiKey != null && !apiKey.isBlank()) {
            System.out.println("API key configured!");
        }
    }
}
```

Notice that we are only checking whether the key exists. We are not printing the actual key.

### E. How Everything Works Together

```text
Step 1: Environment Variable

OPENAI_API_KEY=your_secret_key
              |
              v
Step 2: application.properties

ai.api.key=${OPENAI_API_KEY}
              |
              v
Step 3: Spring Boot

@Value("${ai.api.key}")
              |
              v
Step 4: AI Service

Uses the API key to authenticate requests
to the AI provider.
```

### F. What About GitHub?

Suppose you upload your Spring Boot project to GitHub.

Your `application.properties` contains:

```properties
ai.api.key=${OPENAI_API_KEY}
```

This is safe to commit because it references an environment variable rather than containing the actual secret.

However, never upload files containing the real API key.

If you use a local `.env` file, add it to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

You can provide a sample configuration without a real secret:

```text
OPENAI_API_KEY=replace_with_your_api_key
```

For production, configure secrets through your deployment platform or a secret manager.

---

## 9. Complete Revision: What You Should Remember

| Topic | Important Point |
|---|---|
| API Key | Secret credential used to identify and authorize an application |
| AI Providers | Require keys for authentication, tracking and billing |
| API Authentication | Verifies credentials before granting access |
| Bearer Token | Sends a token through the Authorization header |
| API Key Generation | Generate keys through the provider's dashboard |
| Secure Storage | Use environment variables or secret managers |
| React Security | Never expose secret API keys in frontend code |
| Spring Boot | Read API keys using external configuration |

---

## 10. Interview Questions for Freshers

These are useful questions to prepare for Java Full Stack interviews.

1. What is an API key?
2. Why do AI providers require API keys?
3. What is API authentication?
4. What is Bearer token authentication?
5. What is the purpose of the Authorization header?
6. Why should API keys never be stored in React code?
7. What are environment variables?
8. How do you access environment variables in Spring Boot?
9. What is the purpose of `application.properties`?
10. How do you prevent API keys from being uploaded to GitHub?

---

## 11. Test Your Understanding

Try answering these questions without looking at the lesson.

1. Where should you store an AI provider's secret API key in a React + Spring Boot application?
2. What does Bearer mean in an Authorization header?
3. What does `${OPENAI_API_KEY}` mean in application.properties?
4. Why should API keys not be committed to GitHub?
5. What should you do if your API key is accidentally exposed?

### Final Takeaway

After learning these concepts, your next practical step should be building a small Spring Boot AI integration:

```text
React Frontend
      |
      v
Spring Boot Backend
      |
      v
AI API
      |
      v
AI Response
      |
      v
React Frontend
```

This will help you understand how API keys and authentication work in a real Java Full Stack project.