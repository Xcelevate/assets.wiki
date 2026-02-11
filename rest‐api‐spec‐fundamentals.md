# CORS Masterclass (Cross-Origin Resource Sharing)
Reference : https://github.com/[cloudbackenddev/rest-api-spec-fundamentals](https://github.com/cloudbackenddev/rest-api-spec-fundamentals)

CORS is essential when your API is consumed by browser-based JavaScript applications. This guide covers the theory and provides a hands-on laboratory to master CORS.

## 1. Theory: Understanding CORS

### What is CORS?
Browsers block requests from one origin (e.g., `https://frontend.com`) to a different origin (e.g., `https://api.backend.com`) unless the server explicitly allows it. This is a security feature implemented by browsers, known as the **Same-Origin Policy**.

### CORS Headers
The server controls CORS via specific HTTP headers.

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://frontend.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 86400
```

| Header | Description |
|--------|-------------|
| `Access-Control-Allow-Origin` | Which origins can access the resource. Use `*` for public APIs (allows everyone), or a specific origin like `https://myapp.com`. |
| `Access-Control-Allow-Methods` | Allowed HTTP methods (e.g., `GET, POST`). |
| `Access-Control-Allow-Headers` | Allowed custom headers (e.g., `Authorization`, `X-Custom-Header`). |
| `Access-Control-Max-Age` | How long the browser should cache the preflight response (in seconds). |

### Preflight Request (OPTIONS)
For "non-simple" requests (e.g., requests with custom headers like `Authorization` or Content-Type `application/json`), the browser acts as a scout. It sends a preliminary `OPTIONS` request to check if the actual request is safe to send.

**The Preflight Request:**
```http
OPTIONS /api/users HTTP/1.1
Origin: https://frontend.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type, Authorization
```

**The Preflight Response (Success):**
```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://frontend.com
Access-Control-Allow-Methods: POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
```

---

## 2. Practical Lab: The CORS Experiment

Let's see CORS in action using a simple Java server and an HTML file. We will create a "Bad" server that fails CORS, and then fix it.

### Prerequisites
- **JDK 8+**: To compile and run the Java server.
- **Node.js & npm**: To serve the client file. [Download here](https://nodejs.org/).

### Step 1: Create a "Bad" Server (Java)
Create a file named `SimpleServer.java`. This server allows `GET` requests but **does not** send CORS headers.

**Note**: This example uses the built-in `com.sun.net.httpserver` package (available in JDK 8+).

```java
import com.sun.net.httpserver.HttpServer;
import com.sun.net.httpserver.HttpHandler;
import com.sun.net.httpserver.HttpExchange;
import java.io.IOException;
import java.io.OutputStream;
import java.net.InetSocketAddress;

public class SimpleServer {
    public static void main(String[] args) throws IOException {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/", new MyHandler());
        server.setExecutor(null); // creates a default executor
        server.start();
        System.out.println("API Server running on port 8080...");
    }

    static class MyHandler implements HttpHandler {
        @Override
        public void handle(HttpExchange t) throws IOException {
            // Handle Preflight (OPTIONS)
            if (t.getRequestMethod().equalsIgnoreCase("OPTIONS")) {
                // Return 204 but NO CORS headers (Fail case)
                t.sendResponseHeaders(204, -1);
                return;
            }

            String response = "{\"message\": \"Hello from API!\"}";
            t.getResponseHeaders().set("Content-Type", "application/json");
            t.sendResponseHeaders(200, response.length());
            OutputStream os = t.getResponseBody();
            os.write(response.getBytes());
            os.close();
        }
    }
}
```

### Step 2: Create a Client (HTML)
Create a file named `index.html`. This assumes you will open it in your browser (which acts as a different origin if opened as a file or on a different local port).

```html
<!DOCTYPE html>
<html>
<body>
    <h1>CORS Test</h1>
    <button onclick="callApi()">Call API</button>
    <p id="output" style="margin-top: 20px; font-weight: bold;"></p>

    <script>
        async function callApi() {
            const output = document.getElementById('output');
            output.innerText = "Calling API...";
            output.style.color = "black";

            try {
                // Attempt to fetch with a CUSTOM HEADER (Triggers Preflight)
                const response = await fetch('http://localhost:8080/', {
                    headers: { 'X-Custom-Header': 'PreflightTest' }
                });
                const data = await response.json();
                output.innerText = "Success: " + data.message;
                output.style.color = "green";
            } catch (error) {
                output.innerText = "Error (Check Console F12): " + error;
                output.style.color = "red";
                console.error('CORS Error Details:', error);
            }
        }
    </script>
</body>
</html>
```

### Step 3: Run the Experiment (Fail Case)
1.  **Compile and Run the Java server**:
    ```bash
    javac SimpleServer.java
    java SimpleServer
    ```
2.  **Open `index.html`**:
    *   **Option A (Easiest)**: Just double-click `index.html` in your file explorer. Your browser will treat the origin as `null` or `file://`.
    *   **Option B (Better)**: Serve it using `http-server` on a different port:
        ```bash
        # In a separate terminal
        npx http-server -p 3000
        ```
        Then visit `http://localhost:3000/index.html`.
3.  **Click "Call API"**.
4.  **Observe**: You will see an error!
    *   **Browser Console**:
        > *Access to fetch at 'http://localhost:8080/' from origin 'http://localhost:3000' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.*

### Step 4: Fix the Server (Success Case)
Update `SimpleServer.java` to send the correct headers in the `handle` method.

```java
    static class MyHandler implements HttpHandler {
        @Override
        public void handle(HttpExchange t) throws IOException {
            // FIX: Set CORS Headers for ALL requests (including preflight)
            t.getResponseHeaders().set("Access-Control-Allow-Origin", "http://localhost:8081");
            t.getResponseHeaders().set("Access-Control-Allow-Methods", "GET, POST, OPTIONS");
            t.getResponseHeaders().set("Access-Control-Allow-Headers", "X-Custom-Header, Content-Type");

            // Handle Preflight
            if (t.getRequestMethod().equalsIgnoreCase("OPTIONS")) {
                t.sendResponseHeaders(204, -1);
                return;
            }

            String response = "{\"message\": \"Hello from API!\"}";
            t.getResponseHeaders().set("Content-Type", "application/json");
            
            t.sendResponseHeaders(200, response.length());
            OutputStream os = t.getResponseBody();
            os.write(response.getBytes());
            os.close();
        }
    }
```

5.  **Recompile and Restart**:
    *   Stop the server (Ctrl+C).
    *   `javac SimpleServer.java`
    *   `java SimpleServer`
6.  **Click "Call API"** again.
7.  **Result**: The text "Hello from API!" should appear in green.

---

## 3. Interactive FAQ

**Q: My React app on `localhost:3000` can't call my backend on `localhost:8080`. Why?**
**A:** Even though they are both "localhost", the **ports are different** (3000 vs 8080). This makes them different origins. You must enable CORS on port 8080.

**Q: Can I just use `Access-Control-Allow-Origin: *` everywhere?**
**A:** Only for public APIs (like a weather API). For private user data, you should specify the exact origin (e.g., `https://my-app.com`) to prevent malicious sites from reading your users' data if they are logged in.

**Q: How do I handle CORS in Production?**
**A:** In production, your backend should dynamically check the `Origin` header of the request against a whitelist of allowed domains (e.g., `['https://myapp.com', 'https://admin.myapp.com']`) and mirror that origin back in the `Access-Control-Allow-Origin` header.
------------------------------------------------------------------------------------------------------------------------------------------------------
# Digital Signatures and Self-Signed Certificates

This document explains the theory behind digital signatures and certificates, followed by a hands-on guide to creating self-signed certificates using OpenSSL.

## 1. Theory: Digital Signatures

### What is a Digital Signature?
A digital signature is a cryptographic mechanism used to verify the authenticity and integrity of digital data. It is the digital equivalent of a handwritten signature or a stamped seal, but it offers far more inherent security.

Digital signatures rely on **Asymmetric Cryptography** (Public-Key Cryptography), which uses a pair of keys:
*   **Private Key**: Kept secret by the owner. Used for *signing*.
*   **Public Key**: Shared with everyone. Used for *verifying*.

### Quick Reference: Signing vs. Encryption

| Goal | Action | Sender Uses | Receiver Uses |
| :--- | :--- | :--- | :--- |
| **Digital Signature** | Prove Authenticity | **Private Key** (Sign) | **Public Key** (Verify) |
| **Encryption** | Keep it Secret | **Public Key** (Encrypt) | **Private Key** (Decrypt) |

### The Goals
1.  **Authentication**: Verifies that the message came from the claimed sender (since only they have the private key).
2.  **Integrity**: Verifies that the message was not altered in transit (any change to the data invalidates the signature).
3.  **Non-Repudiation**: The signer cannot deny having signed the message (as only their private key could have created the specific signature).

### How It Works

#### The Signing Process (Sender)
1.  **Hash**: A cryptographic hash function (like SHA-256) is applied to the original data to create a fixed-size **Digest**. This ensures efficiency and integrity.
2.  **Encrypt**: The Digest is encrypted using the sender's **Private Key**.
3.  **Result**: This encrypted digest is the **Digital Signature**. It is attached to the original data.

#### The Verification Process (Receiver)
1.  **Decrypt**: The receiver takes the digital signature and decrypts it using the sender's **Public Key**. This reveals the *original* Digest.
2.  **Hash**: The receiver takes the received data and applies the *same* hash function to create a *new* Digest.
3.  **Compare**: The receiver compares the *decrypted* Digest with the *calculated* Digest.
    *   If they match, the signature is **valid**.
    *   If they differ, the data was tampered with or not signed by the claimed key.

### Visualization (Mermaid)

```mermaid
sequenceDiagram
    %% Accessible Colors
    %% Sender: Blue #E6F3FF
    %% Receiver: Green #E6FFFA
    %% Notes/Actions: Yellow #FFFFE0 / Gray #F5F5F5
    
    actor Sender
    actor Receiver
    
    rect rgb(230, 243, 255)
    Note over Sender: Signing Phase
    Sender->>Sender: Hash(Data) -> Digest
    Sender->>Sender: Encrypt(Digest, PrivateKey) -> Signature
    Sender->>Receiver: Sends Data + Signature
    end
    
    rect rgb(230, 255, 250)
    Note over Receiver: Verification Phase
    Receiver->>Receiver: Decrypt(Signature, PublicKey) -> DecryptedDigest
    Receiver->>Receiver: Hash(ReceivedData) -> CalculatedDigest
    
    alt Digests Match
        Receiver->>Receiver: VALID: Data is authentic & unchanged
    else Digests Do Not Match
        Receiver->>Receiver: INVALID: Data corrupted or fake sender
    end
    end
```

---

## 2. Practical: Hashing in Action

Before diving into certificates, it's crucial to understand hashing, as it's the foundation of digital signatures.

### What is a Hash?
A hash function takes input data of any size and produces a fixed-size string of characters (the hash). 
*   **Deterministic**: Same input always produces the same hash.
*   **One-way**: You cannot reverse the hash to get the original data.
*   **Avalanche Effect**: A tiny change in input produces a completely different hash.

### Hands-On: Hashing with OpenSSL

Try these commands in your terminal to see hashing in action.

**1. Create a simple text file:**
```bash
echo "Hello World" > message.txt
```

**2. Generate a SHA-256 hash:**
```bash
openssl dgst -sha256 message.txt
# Output example: SHA256(message.txt)= a591a6d40bf420404a011733cfb7b190d62c65bf0bcda32b57b277d9ad9f146e
```

**3. Modify the file slightly:**
```bash
echo "Hello World." > message.txt
# Added a period
```

**4. Generate the hash again:**
```bash
openssl dgst -sha256 message.txt
# Output example: SHA256(message.txt)= f960d705c74323c6d74112e457F89786a34559c3a07205166f272a2752119932
```
*Notice completely different the hash is! This demonstrates the "Avalanche Effect".*

### Student Exercise 1: Hashing
1.  Create a file named `contract.txt` with the text: "I agree to pay $100".
2.  Generate the SHA-256 hash of this file. Record the first 4 characters.
3.  Change "$100" to "$1000".
4.  Generate the hash again. 
5.  **Question**: Did the hash change significantly or just slightly? What does this tell you about the reliability of hashing for detecting tampering?

---

## 3. Theory: Digital Certificates & CAs

While a digital signature proves *ownership* of a private key, it doesn't prove *who* the owner is. This is where **Digital Certificates** come in.

### What is a Digital Certificate?
A digital certificate is like a digital passport. It binds a **Public Key** to an **Identity** (like a person, organization, or domain name).

It contains:
*   **Subject Info**: Name, Organization, Domain (CN).
*   **Public Key**: The subject's public key.
*   **Issuer Signature**: A digital signature from a trusted third party (Certificate Authority) verifying this binding.

### Certificate Authority (CA)
A CA is a trusted entity that issues digital certificates.
1.  **Root CA**: The highest level of trust. Root certificates are pre-installed in browsers and OSs.
2.  **Intermediate CA**: Trusted by the Root CA to issue certificates on its behalf.
3.  **Leaf Certificate**: The end-entity certificate (e.g., for `google.com`).

### Chain of Trust
When a browser visits a website, it verifies the certificate by checking its issuer's signature. It follows the chain up until it reaches a trusted Root CA.

### Self-Signed Certificates
A **Self-Signed Certificate** is a certificate where the issuer is the same as the subject.
*   **Issuer**: Same as Subject.
*   **Signature**: Signed with its own Private Key.
*   **Trust**: Not trusted by browsers/OSs by default (because anyone can sign their own certificate).
*   **Use Cases**: Internal testing, development environments, intranets where you can manually distribute the certificate.

---

## 4. Student Exercise 2: Analyzing Real-World Certificates (Google.com)

**Goal**: Inspect the certificate of a major website (google.com) to understand how the Chain of Trust works in the real world.

### Step 1: Fetch the Certificate Chain
We will use `openssl s_client` to connect to google.com and retrieve its certificate information.

Run the following command in your terminal:

```bash
openssl s_client -connect google.com:443 -showcerts
```
*   `s_client`: A generic SSL/TLS client tool.
*   `-connect google.com:443`: Connect to Google on the standard HTTPS port.
*   `-showcerts`: Display the entire certificate chain sent by the server.

### Step 2: Analyze the Output (Key Findings)
The output is long, but here is a "Cheat Sheet" for what you just saw in the terminal:

1.  **The Chain of Trust**: Look for `Certificate chain`.
    - `0 s:CN=*.google.com`: The **Leaf** (website) certificate.
    - `1 s:CN=WE2`: The **Intermediate CA** that signed Google's cert.
    - `2 s:CN=GTS Root R4`: The **Root CA** (or a link to it).
    *Check the `i:` (Issuer) and `s:` (Subject) of each level to see how the "Chain" is linked.*

2.  **Subject Alternative Name (SAN)**: 
    - Search for `X509v3 Subject Alternative Name`.
    - Notice that one certificate for `*.google.com` also covers `youtube.com`, `android.com`, and hundreds of other domains!

3.  **Validity**:
    - Look for `Not Before` and `Not After`.
    - Big sites like Google often use short-lived certificates (e.g., 3 months) for better security through rotation.

4.  **Public Key Info**:
    - Search for `Public Key Algorithm`.
    - Modern sites use `id-ecPublicKey` (Elliptic Curve) which is much faster and uses smaller keys than older RSA keys for the same security.

### Step 3: Deep Dive into Details (Optional)
To see the certificate details in a readable format, we can pipe the output to `openssl x509`.

Run this command:
```bash
echo | openssl s_client -connect google.com:443 | openssl x509 -noout -text
```

**Find the following information:**
1.  **Issuer**: Who issued this certificate? (e.g., Google Trust Services).
2.  **Validity**:
    *   `Not Before`: When did it become valid?
    *   `Not After`: When does it expire? (Notice how short the validity period usually is for big sites!).
3.  **Subject Alternative Name (SAN)**:
    *   Scroll down to `X509v3 Subject Alternative Name`.
    *   See how many other domains this one certificate covers (e.g., `youtube.com`, `android.com`).

---

## 5. Hands-On: Self-Signing with OpenSSL

In this section, we will generate a self-signed certificate. This is essentially acting as your own Certificate Authority.

### Prerequisites
*   **OpenSSL**: Ensure OpenSSL is installed. It comes pre-installed on macOS and most Linux distros. On Windows, use Git Bash or WSL.

### Step 1: Generate a Private Key
First, we need a private key. This key will be used to sign the certificate.

```bash
# Generate a 2048-bit RSA private key and save it to 'my-key.pem'
openssl genrsa -out my-key.pem 2048
```
*   `genrsa`: Command to generate RSA private key.
*   `-out my-key.pem`: Output file.
*   `2048`: Key size in bits (2048 is standard secure).

### Step 2: Create a Certificate Signing Request (CSR)
A CSR contains your identity information (Country, Org, Domain) and your Public Key. Normally, you send this to a CA (like VeriSign or Let's Encrypt). For self-signing, we just process it ourselves.

```bash
# Create a CSR using the private key
openssl req -new -key my-key.pem -out my-request.csr
```
*   `req -new`: Create a new request.
*   `-key my-key.pem`: Use the key we just generated.
*   Interactive prompts will appear. You can enter `.` to leave fields empty. The most important field is **Common Name (CN)** (e.g., `localhost` or `mydomain.local`).

### Step 3: Generate the Self-Signed Certificate
Now, we act as the CA and sign our own request using our own private key.

```bash
# Sign the CSR with the private key to create a certificate valid for 365 days
openssl x509 -req -days 365 -in my-request.csr -signkey my-key.pem -out my-cert.crt
```
*   `x509`: Standard for Public Key Infrastructure (PKI).
*   `-req`: Data is a CSR.
*   `-days 365`: Validity period.
*   `-in`: Input CSR.
*   `-signkey`: Key used to sign the certificate (self-signing).
*   `-out`: Output certificate file.

### Workflow Visualization

```mermaid
flowchart LR
    %% Accessible Colors
    %% Nodes: Light Gray #F0F0F0 with High Contrast Text
    %% Self-Signed Path: Orange #FFD700
    %% CA Path: Blue #87CEEB
    
    classDef default fill:#F0F0F0,stroke:#333,stroke-width:1px,color:#000;
    classDef selfSigned fill:#FFD700,stroke:#d4b106,stroke-width:2px,color:#000;
    classDef caPath fill:#87CEEB,stroke:#5cadcf,stroke-width:2px,color:#000;

    A[Start] --> B[Generate Private Key]
    B --> C[Create CSR]
    C --> D{Signing Authority?}
    D -- Trusted CA --> E[Send CSR to CA]:::caPath
    E --> F[CA Signs with CA Key]:::caPath
    D -- Self-Signed --> G[Sign CSR with OWN Key]:::selfSigned
    F --> H[Receive Trusted Cert]:::caPath
    G --> I[Receive Self-Signed Cert]:::selfSigned
```

### Verifying the Contents
You can inspect the contents of your new certificate:

```bash
openssl x509 -in my-cert.crt -text -noout
```
Look for the **Issuer** and **Subject** fields. In a self-signed certificate, they will be identical.

---

## 6. Student Exercise 3: Be Your Own CA
**Goal**: Create a valid self-signed certificate for a fictional local website development environment.

**Scenario**: You are developing a website locally called `dev.my-awesome-site.local`. You need to enable HTTPS for testing, so you need a certificate.

**Tasks**:
1.  **Generate Key**: Create a private key named `dev-site.key`.
2.  **Create CSR**: Generate a Certificate Signing Request named `dev-site.csr`.
    *   *Important*: When asked for "Common Name", enter `dev.my-awesome-site.local`.
3.  **Self-Sign**: Generate the certificate `dev-site.crt` valid for **30 days**.
4.  **Verification**: 
    - Run the command to inspect the certificate.
    - Confirm the **Issuer** is the same as the **Subject**.
    - Confirm the **Validity** shows it expires in 30 days.

**Bonus Challenge**:
Find the command to view the "Modulus" (Public Key) of both the Private Key and the Certificate. They should match.
*Hint: `openssl rsa -noout -modulus -in ...` and `openssl x509 -noout -modulus -in ...`*
------------------------------------------------------------------------------------------------------------------------------------------------------
# HTTP Caching & ETag Masterclass

HTTP Caching is a critical performance optimization mechanism. It allows browsers and intermediate proxies to store responses and reuse them for subsequent requests, reducing latency and server load.

## 1. Theory: How Caching Works

### The Cache-Control Header
The primary way a server controls caching is via the `Cache-Control` header.

| Directive | Meaning |
|-----------|---------|
| `max-age=<seconds>` | How long (in seconds) the response is "fresh". Browser won't ask server again until this time passes. |
| `no-cache` | **Confusing name!** It means "Do not use the cache *without validating* with the server first". It forces a conditional request (ETag check). |
| `no-store` | **Never** store this response. Use for sensitive data (banking info). |
| `public` | Can be cached by anyone (CDNs, proxies, browsers). |
| `private` | Can only be cached by the end-user's browser (e.g., user-specific profile data). |

### The Validator: ETag (Entity Tag)
An **ETag** is a unique fingerprint (hash) of the resource.
1.  Server sends `ETag: "v1-hash"` with the response.
2.  Browser saves the response + ETag.
3.  Next time, browser sends `If-None-Match: "v1-hash"` to ask: *"Do you have a newer version than this?"*
4.  **Scenario A (No Change)**: Server replies `304 Not Modified` (Body is empty). Browser uses cached copy. **(Fast!)**
5.  **Scenario B (Changed)**: Server replies `200 OK` with new Body and new `ETag`.

#### Sequence Diagram (ETag Workflow)
```mermaid
sequenceDiagram
    participant Client
    participant Server

    Note over Client, Server: 1. Initial Request (Cold Cache)
    Client->>Server: GET /api/data
    Server-->>Client: 200 OK (Body: "Hello", ETag: "abc-123")
    Note over Client: Client caches: Body="Hello", ETag="abc-123"

    Note over Client, Server: 2. Subsequent Request (Revalidation)
    Client->>Server: GET /api/data
    Client->>Server: If-None-Match: "abc-123"
    
    alt Resource Unchanged
        Server-->>Client: 304 Not Modified (Empty Body)
        Note over Client: Client uses cached "Hello"
    else Resource Changed
        Server-->>Client: 200 OK (Body: "New Data", ETag: "xyz-789")
        Note over Client: Client updates cache
    end
```

---

## 2. Practical Lab: Caching with HTTPBin

We will use `httpbin.org` and `curl` to demonstrate caching behavior.

### Exercise 1: Cache-Control (max-age)
Let's see how `max-age` affects browser behavior. Since `curl` doesn't cache by itself, we inspect the headers.

**Request:**
```bash
curl -v -i "https://httpbin.org/cache/60"
```
*   `/cache/60`: Tells httpbin to return a `Cache-Control: max-age=60` header.

**Response Analysis:**
```http
HTTP/1.1 200 OK
...
Cache-Control: public, max-age=60
Date: Mon, 01 Jan 2024 10:00:00 GMT
...
```
*   **Interpretation**: "You can reuse this response for the next 60 seconds without talking to me."

### Exercise 2: ETag & 304 Not Modified
This is the most important concept to master. We will manually simulate the browser's behavior.

#### Step 1: Get the Resource (Find the ETag)
Run this command to get a resource with an ETag.
```bash
curl -v -i "https://httpbin.org/etag/my-test-tag"
```
*   `/etag/{etag}`: Tells httpbin to respond with the specified ETag.

**Output (Server Response):**
```http
HTTP/1.1 200 OK
Date: ...
ETag: "my-test-tag"
Content-Length: ...

(Response Body...)
```
Found the ETag: `"my-test-tag"`.

#### Step 2: Simulate Revalidation (The "If-None-Match" Header)
Now, pretend we are the browser. We have the file, but we want to know if it changed. We send the ETag back.

```bash
curl -i -H "If-None-Match: \"my-test-tag\"" "https://httpbin.org/etag/my-test-tag"
```
*   **Note**: We must escape quotes `\"` because ETags are strings. ETag format is strict!

**Output (The Magic):**
```http
HTTP/1.1 304 NOT MODIFIED
Date: ...
Connection: keep-alive
(Empty Body)
```
*   **Result**: The server returned `304`. No body was transferred. Bandwidth saved!

#### Step 3: Simulate a Change (Mismatch)
What if the file changed? Let's send an old/wrong ETag.

```bash
curl -i -H "If-None-Match: \"old-tag\"" "https://httpbin.org/etag/my-test-tag"
```

**Output:**
```http
HTTP/1.1 200 OK
ETag: "my-test-tag"
...
(Response Body...)
```
*   **Result**: The server saw the tags didn't match, so it sent the full `200 OK` response with the current data.

---

## 3. Interactive Scenario for Students

**Scenario**:
You are building a News Feed API. The news changes every 5 minutes.
However, you have a critical "Breaking News" banner that must update *instantly*.

**Question**: How do you configure caching for these two endpoints?

1.  `GET /api/news-feed` (Updates every 5 mins)
2.  `GET /api/breaking-news` (Must be instant)

<details>
<summary><b>Answer Key:</b></summary>

1.  **News Feed**: `Cache-Control: max-age=300` (5 minutes).
    *   *Why?* It's okay if users see 4-minute-old news. Greatly reduces server load.
2.  **Breaking News**: `Cache-Control: no-cache`.
    *   *Why?* `no-cache` forces the browser to check with the server (ETag) every time. If nothing changed, it gets a `304` (fast). If news broke, it gets `200` (instant update).
    *   *Wrong Answer*: `no-store` (This prevents caching entirely, meaning full download every time, even if nothing changed. `no-cache` is better/smarter).
</details>

------------------------------------------------------------------------------------------------------------------------------------------------------
# HTTP Cookies Masterclass

Cookies are small pieces of data that a server sends to a user's web browser. The browser may store it and send it back with later requests to the same server.

## 1. Theory: Understanding Cookies

### What are Cookies Used For?
1.  **Session Management**: Logins, shopping carts, game scores.
2.  **Personalization**: User preferences, themes, language settings.
3.  **Tracking**: Recording and analyzing user behavior.

### How Cookies Work
The communication happens via HTTP Headers:

1.  **Server Sets Cookie**: The server sends a `Set-Cookie` header in the response.
2.  **Browser Stores Cookie**: The browser saves this data (if valid).
3.  **Client Sends Cookie**: For every subsequent request to the **same domain**, the browser automatically includes the `Cookie` header.

#### Sequence Diagram
```mermaid
sequenceDiagram
    participant Browser as Client (Browser)
    participant Server

    Note over Browser, Server: 1. First Request (No Cookie)
    Browser->>Server: GET /login
    Server-->>Browser: 200 OK
    Server-->>Browser: Set-Cookie: session_id=abc12345 (Secure, HttpOnly)

    Note over Browser: Browser stores cookie: session_id=abc12345

    Note over Browser, Server: 2. Subsequent Request (Cookie Included)
    Browser->>Server: GET /dashboard
    Browser->>Server: Cookie: session_id=abc12345
    Server-->>Browser: 200 OK (User is logged in)
```

### Anatomy of a Cookie
A cookie is a key-value pair with optional attributes that control its behavior.

`Set-Cookie: <name>=<value>; [Attributes]`

| Attribute | Description | Impact |
|-----------|-------------|--------|
| `Secure` | Send only over HTTPS | Prevents theft over unencrypted connections. |
| `HttpOnly` | Inaccessible to JavaScript | Prevents XSS attacks (malicious scripts stealing cookies). |
| `SameSite` | `Strict`, `Lax`, or `None` | Controls when cookies are sent with cross-site requests (CSRF protection). |
| `Domain` | e.g., `example.com` | Defines which hosts can receive the cookie. |
| `Path` | e.g., `/admin` | Defines which URL paths can receive the cookie. |
| `Expires` / `Max-Age` | Date or Seconds | Defines when the cookie is deleted. If missing, it's a **Session Cookie** (deleted when browser closes). |

---

## 2. Practical Lab: Cookies with HTTPBin

We will use `httpbin.org` (or a local instance) and `curl` to experiment with cookies.

### Tools Needed
*   **curl**: Command line tool for transferring data.
*   **httpbin**: A simple HTTP request & response service.

### Exercise 1: Setting a Cookie
Let's ask the server to set a cookie for us.

**Command:**
```bash
curl -i "https://httpbin.org/cookies/set?user_name=john_doe&theme=dark"
```
*   `-i`: Include protocol headers in the output (so we can see `Set-Cookie`).
*   `/cookies/set`: Endpoint that sets cookies based on query parameters.

**Response Analysis:**
Look for the `Set-Cookie` headers:
```http
HTTP/1.1 302 FOUND
...
Set-Cookie: user_name=john_doe; Path=/
Set-Cookie: theme=dark; Path=/
Location: /cookies
...
```
*Note: httpbin redirects to `/cookies` to show you the cookies it received.*

### Exercise 2: Sending Cookies (Simulating the Browser)
Since `curl` doesn't automatically store cookies like a browser, we have to manually send them or use a "cookie jar".

**Manual Method:**
```bash
curl -H "Cookie: user_name=john_doe; theme=dark" "https://httpbin.org/cookies"
```

**Response:**
```json
{
  "cookies": {
    "theme": "dark", 
    "user_name": "john_doe"
  }
}
```
The server received our cookies!

**Cookie Jar Method (Better):**
This saves cookies to a file and reuses them, acting like a real browser.

1.  **Set & Save**:
    ```bash
    curl -c cookies.txt "https://httpbin.org/cookies/set?session_id=Secret123"
    ```
    *   `-c cookies.txt`: Write cookies ("cookie jar") to this file.

2.  **Use & Send**:
    ```bash
    curl -b cookies.txt "https://httpbin.org/cookies"
    ```
    *   `-b cookies.txt`: Read cookies from this file.

### Exercise 3: Deleting a Cookie
To delete a cookie, the server sets its expiration date to the past.

**Simulate Deletion:**
```bash
curl -i "https://httpbin.org/cookies/delete?session_id"
```

**Response:**
```http
Set-Cookie: session_id=; Expires=Thu, 01 Jan 1970 00:00:00 GMT; Path=/
```
*   The value is empty.
*   The `Expires` date is in 1970 (Unix Epoch), instantly invalidating it.

---

## 3. Security Analysis

### HttpOnly Flag (The XSS Shield)
This is critical for security.
*   **With HttpOnly**: `document.cookie` in JavaScript returns **nothing**. Malicious scripts cannot read the session ID.
*   **Without HttpOnly**: `document.cookie` reveals the session ID, allowing attackers to hijack the account.

### SameSite Attribute (The CSRF Shield)
This prevents Cross-Site Request Forgery (CSRF).
*   `SameSite=Strict`: Cookie is **never** sent on cross-site requests (e.g., clicking a link from Facebook to your bank).
*   `SameSite=Lax` (Default): Cookie is sent when navigating to the origin site (safe top-level navigation) but not on sub-requests (images, frames).
*   `SameSite=None`: Cookie is sent on all interactions (requires `Secure` attribute).

### Interactive Question
> You are building a banking app. You store the `session_id` in a cookie.
> 1. Should you allow JavaScript to access it?
> 2. Should it be sent over HTTP?
> 3. What attributes must you set?
>
<details>
<summary><b>Click to see the answers</b></summary>

> **Answers:**
> 1. **No**. Set `HttpOnly`.
> 2. **No**. Set `Secure`.
> 3. **Result**: `Set-Cookie: session_id=xyz; Secure; HttpOnly; SameSite=Strict`

</details>

---

## 4. Hands-On: Chrome DevTools

The most common way developers interact with cookies is through the browser's Developer Tools.

### Step 1: Open the Cookie Panel
1.  Open Google Chrome and visit [httpbin.org/cookies/set?mycookie=tasty](https://httpbin.org/cookies/set?mycookie=tasty).
2.  Press **F12** (or Right Click -> Inspect) to open DevTools.
3.  Go to the **Application** tab (you might need to click the `>>` arrows if it's hidden).
4.  In the left sidebar, expand **Storage** -> **Cookies**.
5.  Click on `https://httpbin.org`.

### Step 2: Analyze the Columns
You will see a table with your cookies. Important columns to understand:

| Column | Meaning |
|--------|---------|
| **Name** | The key of the cookie (e.g., `mycookie`). |
| **Value** | The data stored (e.g., `tasty`). |
| **Domain** | Who can access this cookie (e.g., `httpbin.org`). |
| **Path** | URL path restriction (usually `/`). |
| **Expires / Max-Age** | When it dies. "Session" means it dies when you close the browser. |
| **HttpOnly** | A checkmark `✓` means JavaScript **cannot** access it. |
| **Secure** | A checkmark `✓` means it requires HTTPS. |
| **SameSite** | `Strict`, `Lax`, or `None`. |

### Step 3: Modify a Cookie
You can edit cookies directly in this panel!
1.  Double-click the **Value** of `mycookie`.
2.  Change it to `super_tasty` and press Enter.
3.  Refresh the page.
    *   The website now receives `super_tasty` from your browser!

### Step 4: Delete a Cookie
1.  Click the cookie to select it.
2.  Press the `Delete` key on your keyboard (or right-click -> "Delete").
3.  Refresh the page.
    *   The cookie is gone.

---

---

## 5. Bonus: The "Untouchable" Cookie Challenge

This hidden exercise demonstrates the power of the `HttpOnly` flag. 

<details>
<summary><b>🕵️ Click to reveal the Secret Cookie Challenge</b></summary>

### The Setup
We will use a special endpoint that sets two cookies: one normal and one `HttpOnly`.

1.  **Open this URL in your browser**:
    [https://httpbin.org/response-headers?Set-Cookie=secret_val%3Dantigravity%3B%20HttpOnly&Set-Cookie=normal_val%3Dvisible](https://httpbin.org/response-headers?Set-Cookie=secret_val%3Dantigravity%3B%20HttpOnly&Set-Cookie=normal_val%3Dvisible)
2.  Open **DevTools** (**F12**) and go to the **Application** tab -> **Cookies** -> `https://httpbin.org`.
3.  **Observe**:
    *   `normal_val` is present.
    *   `secret_val` is present and has a checkmark `✓` in the **HttpOnly** column.

### The Attack (Client-Side Modification)
Now, let's try to access and modify these cookies using JavaScript, just like a hacker might do via an XSS (Cross-Site Scripting) attack.

1.  Switch to the **Console** tab in DevTools.
2.  Type `document.cookie` and press **Enter**.
    *   **Result**: You only see `"normal_val=visible"`. The `secret_val` is **invisible** to JavaScript!
3.  Try to cheat and overwrite the secret cookie:
    ```javascript
    document.cookie = "secret_val=hacked";
    ```
4.  Type `document.cookie` again.
    *   **Result**: It might seem like it worked (you might see `secret_val=hacked` in the console output), but look closer.
5.  Go back to the **Application** tab -> **Cookies**.
    *   **The Truth**: The original `secret_val` with the value `antigravity` is **still there and untouched!** The browser protected it from being modified by your script because of the `HttpOnly` flag. You may have created a *new* cookie named `secret_val`, but the sensitive one remains secure.

### Why this matters
If `secret_val` was your `session_id`, a hacker's script could NOT steal it or change it, even if they found a way to run code on your page. This is the first line of defense against session hijacking.

</details>

------------------------------------------------------------------------------------------------------------------------------------------------------
# OAuth2, OpenID Connect, and JWT Masterclass

This guide demystifies modern authentication and authorization protocols. We will cover the theory, manually inspect tokens, and perform a real-world integration with Google APIs.

## 1. Theory: The Big Three

### 1.1 OAuth2 (Delegated Authorization)
**Analogy**: Valet Key.
You give a valet driver a key that opens the car and starts the engine, but doesn't open the trunk. You (Resource Owner) delegate specific access to the Valet (Client) to use your Car (Resource).

*   **Goal**: "Allow this app to access my photos."
*   **Result**: An **Access Token**.
*   **Roles**:
    *   **Resource Owner**: You (the user).
    *   **Client**: The application (e.g., a website).
    *   **Authorization Server**: The system verifying your identity (e.g., Google, Auth0).
    *   **Resource Server**: The API holding your data (e.g., Google Photos API).

### 1.2 OpenID Connect - OIDC (Authentication)
**Analogy**: ID Card.
OAuth2 was only about *access*. It didn't tell the app *who* you are. OIDC adds an identity layer on top of OAuth2.

*   **Goal**: "Log in with Google."
*   **Result**: An **ID Token** (usually a JWT).
*   **Info**: Contains user details like `name`, `email`, `sub` (subject/user ID).

### 1.3 JWT (JSON Web Token)
**Analogy**: A sealed, transparent envelope.
A standardized container for sending data between parties. It is signed, so if anyone changes the data, the seal (signature) breaks.

---

## 2. JWT Anatomy

A JWT is just a long string comprising three parts separated by dots (`.`):
`Header.Payload.Signature`

### Part 1: Header (Algorithm & Token Type)
Describes *how* the token is signed.
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### Part 2: Payload (Claims)
The actual data. Standard claims include:
*   `sub` (Subject): User ID (e.g., "1234567890").
*   `name`: "John Doe".
*   `exp` (Expiration): Timestamp when the token dies.
*   `iat` (Issued At): Timestamp when it was created.

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```

### Part 3: Signature
Used to verify the token hasn't been tampered with.
`HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)`

---

## 3. Hands-On: Using jwt.io

**Goal**: Inspect and understand a JWT without writing code.

1.  Go to **[jwt.io](https://jwt.io)**.
2.  Scroll to the "Debugger" section.
3.  **Experiment**:
    *   Look at the **Encoded** side (Left). Change a single character.
    *   Look at the **Decoded** side (Right). Notice the "Signature Verified" box at the bottom turns invalid/red.
    *   This proves that you cannot fake a token without the private key/secret.

---

## 4. Practical Lab: OIDC Playground & Brokered Auth

We will use the **[OpenID Connect Playground](https://openidconnect.net/)** to simulate a real application flow using Auth0 as an Identity Broker.

### Step 1: Configuration
1.  Open the [OIDC Playground](https://openidconnect.net/).
2.  Click Start button on  Redirect to OpenID Connect Server


### Step 2: The Authentication Flow
1.  Choose a login method (e.g., Google or GitHub).
2.  After logging in, you are redirected back with an `authorization_code`.
3.  Click **Exchange** to swap the code for tokens.
4.  Click **Verify/View Output** to see the ID Token and Access Token.

---

## 5. Understanding the Roles (The Brokered Flow)

In this lab, Auth0 act as a **broker**. It sits between the Playground and social providers (like Google).

### 5.1 OAuth Roles Mapping

| Role | Actor in Lab | Description |
| :--- | :--- | :--- |
| **Resource Owner** | You | The human logging in. |
| **Client** | OIDC Playground | The app requesting your identity. |
| **Authorization Server** | Auth0 | Issues tokens and validates the client. |
| **Resource Server** | Auth0 /userinfo | The API providing user profile data. |

### 5.2 Brokered Auth Diagram

```mermaid
sequenceDiagram
    participant User
    participant App (OIDC Playground)
    participant Auth0 (Identity Broker)
    participant Google (Social Provider)

    User->>App: Click "Authenticate"
    App->>Auth0: Redirect to /authorize
    Auth0-->>User: Show Social Login buttons (Google/FB)
    User->>Auth0: Select "Continue with Google"
    Auth0->>Google: Redirect to Google Login
    Google-->>User: "Allow Auth0 to access your info?"
    User->>Google: Yes
    Google->>Auth0: Auth Code
    Auth0->>Google: Exchange Code for Google Tokens
    Auth0->>App: Redirect with Auth0 Code
    App->>Auth0: POST /oauth/token (with client_secret)
    Auth0->>App: ID Token + Access Token
```

---

## 6. Security Lab: The "Visible" Secret

### Exercise: The Mystery of the Client Secret
In Step 2, you saw the `client_secret` being sent in a POST request to `/oauth/token`.

**Question**: If this were a React or Angular Single Page App (SPA), should you include the `client_secret` in the code?

<details>
<summary>Click to see Answer</summary>

**NO.**
1.  **Browser is Public**: Anything in frontend code is visible to anyone via "View Source" or DevTools.
2.  **The Fix (PKCE)**: Modern browser apps use **PKCE** (Proof Key for Code Exchange) instead of a secret.
3.  **Confidential vs Public**:
    *   **Confidential Clients** (Backend servers): Use `client_secret`.
    *   **Public Clients** (Browsers/Mobile): Use PKCE.
</details>

---

## 7. Summary Comparison

| Protocol | Purpose | Key Characteristic | Analogy |
| :--- | :--- | :--- | :--- |
| **OAuth2** | Authorization | Delegates access to data. | Valet Key |
| **OIDC** | Authentication | Proves identity (who am I?). | ID Card |
| **JWT** | Data Format | Portable, signed container. | Sealed Envelope |

---

> [!TIP]
> **Key Takeaway**: Treat `client_secret` like a password. Only servers should hold it. If you're building a web frontend, use **PKCE** to keep your app secure!

------------------------------------------------------------------------------------------------------------------------------------------------------
# REST API Assignment: Conference Session Management

## 1. Problem Statement
You are tasked with building a **Conference Session Management System** backend. This system will allow conference organizers to manage the schedule of sessions (talks).

You need to:
1.  **Design a REST API** for managing sessions.
2.  **Create an OpenAPI Specification** for your design.
3.  **Implement a REST API Server** in Java (using standard libraries).
4.  **Implement a REST API Client** in Java to test your server.

## 2. Requirements

### 2.1 Data Model
A **Session** resource should have the following properties:
-   `id`: String (Unique Identifier, e.g., UUID)
-   `title`: String (Title of the talk)
-   `speaker`: String (Name of the speaker)
-   `time`: String (ISO-8601 format, e.g., "10:00")
-   `duration`: Integer (Duration in minutes)

### 2.2 API Requirements
Your API must support the following operations:

| Operation | HTTP Method | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **List Sessions** | `GET` | `/sessions` | specific filtering optional (e.g., by speaker) |
| **Get Session** | `GET` | `/sessions/{id}` | Get details of a single session |
| **Create Session** | `POST` | `/sessions` | Create a new session. Return 201 Created. |
| **Delete Session** | `DELETE` | `/sessions/{id}` | Remove a session. Return 204 No Content. |
| **Update Session**| `PUT` | `/sessions/{id}` | (Optional) Update session details. |

### 2.3 Implementation Constraints
-   **Language**: Java (JDK 11+)
-   **Server Library**: `com.sun.net.httpserver.HttpServer` (No Spring/Jakarta EE)
-   **Client Library**: `java.net.http.HttpClient`
-   **Storage**: In-memory `Map` is sufficient (stateless server not required for this simple lab).

## 3. Deliverables

### Part A: API Design & OpenAPI Spec
Create a file named `conference-api-spec.yaml`.
-   Define `info`, `servers`, `paths`, and `components`.
-   Use proper HTTP status codes.

### Part B: Java Server Implementation
Create `ConferenceServer.java`.
-   Start an HTTP server on port `8080`.
-   Implement handlers for the `/sessions` endpoints.
-   Parse JSON manually (e.g., simplistic string manipulation) or use a tiny library if available (for this assignment, manual string splitting for simple JSON is acceptable to keep it dependency-free).

### Part C: Java Client Implementation
Create `ConferenceClient.java`.
-   Write a main method that:
    1.  Creates 2-3 new sessions.
    2.  Lists all sessions.
    3.  Gets a specific session by ID.
    4.  Deletes a session.
    5.  Verifies the deletion.

## 4. Reference Implementation (Hints)

**Files Provided:**
- `src/com/example/rest/model/Session.java` (Data Model - **Complete**)
- `src/com/example/rest/ConferenceServer.java` (Server - **Skeleton Provided**)
- `src/com/example/rest/ConferenceClient.java` (Client - **Skeleton Provided**)

**Your Task:**
The provided `ConferenceServer.java` and `ConferenceClient.java` files contain `TODO` comments. You need to fill in the missing logic to make the application work.

**Simple Server/Client Example:**
Refer to `SimpleRestServer.java` and `SimpleRestClient.java` to understand the basics of setting up the server and client.

## 5. Bonus Challenge
-   Add error handling: Return `404 Not Found` if a session ID doesn't exist.
-   Add input validation: Ensure `title` is not empty.

------------------------------------------------------------------------------------------------------------------------------------------------------
# REST API Course Requirements & Content

## 1. Course Overview & Objectives
This course is designed to provide a comprehensive understanding of RESTful APIs, from the underlying HTTP protocols to practical implementation in Java.

### Objectives
- Understand the core concepts of HTTP and how they apply to REST.
- Learn the principles of Resource-Oriented Architecture (ROA).
- Master REST API design best practices.
- Gain deep knowledge of the OpenAPI Specification (OAS).
- Implement a REST API server and client using Java.

---

## 2. HTTP Fundamentals
### 2.1 What is HTTP?
Hypertext Transfer Protocol (HTTP) is the foundation of data communication for the World Wide Web. It is an application layer protocol for distributed, collaborative, hypermedia information systems.

### 2.2 HTTP Request/Response Model
- **Request**: Sent by the client (e.g., browser, mobile app) to initiate an action.
  - Components: method, URL, headers, body.
- **Response**: Sent by the server to answer the client's request.
  - Components: status code, headers, body.

#### Visualizing the Flow
```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: HTTP Request (GET /index.html)
    Note over Client,Server: Headers: Host, User-Agent, Accept
    Server-->>Client: HTTP Response (200 OK)
    Note over Client,Server: Headers: Content-Type, Content-Length
    Note over Client,Server: Body: <html>...</html>
```

### 2.3 Statelessness
Each request from client to server must contain all of the information necessary to understand the request, and cannot take advantage of any stored context on the server.

**Interactive Question:**
> *Why is statelessness important for scalability?*
> **Answer:** It allows any server to handle any request, making it easier to scale horizontally since no session state needs to be synchronized between servers.

---

## 3. HTTP Methods
Standard methods (verbs) that indicate the desired action to be performed on the identified resource.

- **GET**: Retrieve a representation of a resource. Safe and Idempotent.
- **POST**: Submit an entity to the specified resource, often causing a change in state or side effects on the server. Not Idempotent.
- **PUT**: Replace all current representations of the target resource with the request payload. Idempotent.
- **PATCH**: Apply partial modifications to a resource. Not Idempotent (theoretically, though often implemented as such).
- **DELETE**: Delete the specified resource. Idempotent.
- **HEAD**: Same as GET, but transfers only the status line and headers (no body). Useful for checking if a resource exists or getting metadata.
- **OPTIONS**: Describes the communication options for the target resource. Used for CORS preflight requests.

### HTTP Methods Comparison Table:
| Method | Safe | Idempotent | Has Body | Use Case |
|--------|------|------------|----------|----------|
| GET | ✅ | ✅ | No | Retrieve resource |
| POST | ❌ | ❌ | Yes | Create resource |
| PUT | ❌ | ✅ | Yes | Replace resource |
| PATCH | ❌ | ❌ | Yes | Partial update |
| DELETE | ❌ | ✅ | No | Remove resource |
| HEAD | ✅ | ✅ | No | Check existence/metadata |
| OPTIONS | ✅ | ✅ | No | CORS preflight, API discovery |

**Problem Statement:**
> You are designing an API to manage user profiles. Which method would you use to:
> 1. Get user details? (GET /users/{id})
> 2. Create a new user? (POST /users)
> 3. Update a user's email address only? (PATCH /users/{id})

### 3.1 Idempotency and Safety
Understanding these properties is crucial for reliable API design.

- **Safe Methods**: Methods that do not modify resources (read-only).
  - Examples: `GET`, `HEAD`, `OPTIONS`.
  - *Key Takeaway*: You can cache these responses safely.

- **Idempotent Methods**: Methods that can be called multiple times with the same outcome as calling it once. `f(x) = f(f(x))`
  - Examples: `GET`, `PUT`, `DELETE`.
  - *Counter-example*: `POST` is NOT idempotent. If you send a "Create Order" request twice, you might get two orders.
  - *Why it matters*: If a client sends a `PUT` request and times out, they can safely retry the request without worrying about corrupting data.

**Interactive Scenario:**
> A payment API uses `POST /payments` to charge a card. If the client retries on timeout, the user might be charged twice. How can we fix this?
> **Solution**: Use an Idempotency Key in the header (e.g., `Idempotency-Key: <uuid>`). The server tracks processed keys and returns the cached response for duplicates.

---

## 4. HTTP Response Codes
Status codes issued by a server in response to a client's request made to the server.

### 4.1 2xx Success
- **200 OK**: Standard response for successful HTTP requests.
- **201 Created**: The request has been fulfilled and resulted in a new resource being created.
- **204 No Content**: The server successfully processed the request and is not returning any content.

### 4.2 3xx Redirection
- **301 Moved Permanently**: The URL of the requested resource has been changed permanently.
- **304 Not Modified**: Indicates that the resource has not been modified since the version specified by the request headers.

### 4.3 4xx Client Error
- **400 Bad Request**: The server cannot or will not process the request due to an apparent client error (e.g., malformed request syntax).
- **401 Unauthorized**: Authentication is required and has failed or has not yet been provided.
- **403 Forbidden**: The request was valid, but the server is refusing action. The user might not have the necessary permissions.
- **404 Not Found**: The requested resource could not be found but may be available in the future.

### 4.4 5xx Server Error
- **500 Internal Server Error**: A generic error message, given when an unexpected condition was encountered and no more specific message is suitable.
- **503 Service Unavailable**: The server is currently unavailable (because it is overloaded or down for maintenance).

---

## 5. Resource-Oriented Architecture (ROA)
ROA is a style of software architecture for distributed hypermedia systems.

### Core Concepts:
- **Resources**: Any information that can be named can be a resource (e.g., a document, an image, a collection of other resources).
- **URIs**: Uniform Resource Identifiers are used to address resources.
- **Representations**: Resources can be represented in various formats (JSON, XML, HTML).
- **Links**: Hypermedia controls (HATEOAS) allow clients to navigate the API dynamically.

#### Resource Relationship Diagram
```mermaid
classDiagram
    class User {
        +id: UUID
        +name: String
        +email: String
    }
    class Order {
        +id: UUID
        +total: Double
        +status: String
    }
    User "1" --> "*" Order : places
```

---

## 6. Advanced REST Concepts

### 6.1 Content Negotiation
The mechanism that is used for serving different representations of a resource at the same URI, so that the user agent can specify which is best suited for the user.
- **Accept Header**: Client tells the server what it can handle (e.g., `application/json`, `application/xml`).
- **Content-Type Header**: Server tells the client what it is sending.

### 6.2 Caching
Improving performance and scalability by storing responses.
- **Cache-Control**: Directives for caching mechanisms in both requests and responses (e.g., `max-age=3600`, `no-cache`).
- **ETag**: A comprehensive mechanism for validation. If the resource hasn't changed, the server returns 304 Not Modified.

### 6.3 Security Fundamentals
- **HTTPS/TLS**: Encryption in transit.
- **Authentication**: Verifying who the user is (Basic Auth, API Keys, OAuth2/OIDC).
- **Authorization**: Verifying what the user is allowed to do (roles, permissions, scopes).

### 6.4 Asynchronous Operations (202 Accepted Pattern)
For long-running operations, avoid blocking the client. Instead, return `202 Accepted` with a status endpoint.

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Worker

    Client->>API: POST /reports/generate
    API-->>Client: 202 Accepted (Location: /status/abc123)
    API->>Worker: Queue job abc123

    loop Polling
        Client->>API: GET /status/abc123
        API-->>Client: 200 OK {"status": "In Progress"}
    end

    Client->>API: GET /status/abc123
    API-->>Client: 303 See Other (Location: /reports/abc123)
    Client->>API: GET /reports/abc123
    API-->>Client: 200 OK (Report Data)
```

**Interactive Scenario:**
> Your API generates PDF reports that take 30 seconds. How do you handle this without a timeout?
> **Solution:** Use the 202 Accepted pattern. Return a status URL and let the client poll for completion.

### 6.5 Distributed Tracing (Correlation-ID)
In microservice architectures, tracing requests across services is essential for debugging.
- Use headers like `Correlation-ID`, `X-Request-ID`, or `X-Trace-ID`.
- The server should log and propagate this ID to downstream services.

```
Request:
  GET /orders/123
  Correlation-ID: 550e8400-e29b-41d4-a716-446655440000

Response:
  HTTP/1.1 200 OK
  Correlation-ID: 550e8400-e29b-41d4-a716-446655440000
  {...}
```

### 6.6 Avoiding "Chatty" APIs & Bulk Operations
- **Chatty APIs**: APIs that require many round-trips to fetch related data are inefficient.
  - *Solution*: Denormalize data, use compound resources (e.g., `/users?include=orders`), or GraphQL.
- **Bulk Operations**: Support batch updates/creates.
  - `PUT /users` with a body containing an array of user objects.
  - `POST /users/batch` for batch creation.

---

## 7. HATEOAS (Hypermedia as the Engine of Application State)
HATEOAS allows clients to navigate the API dynamically using links in responses.

### Example Response with Links:
```json
{
  "orderId": 3,
  "productId": 2,
  "quantity": 4,
  "orderValue": 16.60,
  "links": [
    { "rel": "self", "href": "/orders/3", "method": "GET" },
    { "rel": "cancel", "href": "/orders/3/cancel", "method": "POST" },
    { "rel": "customer", "href": "/customers/5", "method": "GET" }
  ]
}
```

**Key Benefit:** The client doesn't need to hardcode URLs; they can discover actions from the response.

---

## 8. Richardson Maturity Model (RMM)
A model to describe how "RESTful" an API is.

```mermaid
flowchart TD
    L0["Level 0: The Swamp of POX\n(Single URI, all POST)"]
    L1["Level 1: Resources\n(Separate URIs per resource)"]
    L2["Level 2: HTTP Verbs\n(GET, POST, PUT, DELETE)"]
    L3["Level 3: Hypermedia Controls\n(HATEOAS)"]

    L0 --> L1 --> L2 --> L3
```

| Level | Description | Example |
|-------|-------------|---------|
| 0 | Single endpoint, all POST | `POST /api` with action in body |
| 1 | Multiple URIs for resources | `/users`, `/orders` |
| 2 | Uses HTTP methods correctly | `GET /users`, `DELETE /users/1` |
| 3 | Hypermedia links in responses | `links: [{rel: "self", ...}]` |

**Interactive Question:**
> An API has `/users` and `/orders` endpoints, uses GET/POST/PUT/DELETE correctly, but doesn't return any hypermedia links. What level is it?
> **Answer:** Level 2.

---

## 9. REST API Design
Best practices for designing clean, usable, and scalable APIs.

### 9.1 URI Naming Conventions
- **Nouns vs Verbs**: Use nouns in URIs, not verbs.
  - ✅ Good: `/products`
  - ❌ Bad: `/getProducts`
- **Pluralization**: Generally prefer plural nouns for collections.
  - `/users` instead of `/user`
- **Versioning**: Include versioning in the URI or headers.
  - `/v1/users`

---

### 9.2 Path Parameters
Path parameters are used to identify a **specific resource**. They are part of the URL path.

**Syntax:** `/resource/{id}`

#### Example: Get a Single User
```http
GET /users/42
```
**Response:**
```json
{
  "id": 42,
  "name": "Alice",
  "email": "alice@example.com"
}
```

#### Example: Get Orders for a Specific User
```http
GET /users/42/orders
```
**Response:**
```json
[
  { "orderId": 101, "total": 59.99 },
  { "orderId": 102, "total": 24.50 }
]
```

**Try it yourself (curl):**
```bash
curl -k -X GET "https://reqres.in/api/users/2"
```

**Interactive Question:**
> How would you design an endpoint to get a specific product from a specific category?
> **Answer:** `GET /categories/{categoryId}/products/{productId}`

---

### 9.3 Query Parameters
Query parameters are used for **filtering, sorting, searching, and pagination**. They come after the `?` in the URL.

**Syntax:** `/resource?param1=value1&param2=value2`

#### Common Use Cases:

| Use Case | Example |
|----------|--------|
| Filtering | `GET /products?category=electronics` |
| Sorting | `GET /products?sort=price&order=asc` |
| Searching | `GET /products?search=laptop` |
| Pagination | `GET /products?page=2&limit=10` |
| Multiple Filters | `GET /products?category=electronics&minPrice=100&maxPrice=500` |

#### Example: Search with Filters
```http
GET /products?category=electronics&brand=Sony&sort=price&order=desc
```
**Response:**
```json
[
  { "id": 1, "name": "Sony TV 55\"", "price": 899.99 },
  { "id": 2, "name": "Sony Headphones", "price": 299.99 }
]
```

**Try it yourself (curl):**
```bash
curl -k -X GET "https://dummyjson.com/products?category=smartphones&limit=10"
```

**Interactive Question:**
> How would you request users sorted by `created_at` in descending order, only showing active users?
> **Answer:** `GET /users?status=active&sort=created_at&order=desc`

---

### 9.4 Pagination Responses
When returning large collections, always paginate the response to avoid performance issues.

#### Pagination Strategies:

| Strategy | Description | Example |
|----------|-------------|---------|
| **Offset-based** | Use `page` and `limit` | `?page=2&limit=20` |
| **Cursor-based** | Use a cursor/token for next page | `?cursor=eyJpZCI6MTAwfQ==` |

#### Standard Pagination Response Structure:
```json
{
  "data": [
    { "id": 21, "name": "User 21" },
    { "id": 22, "name": "User 22" }
  ],
  "pagination": {
    "currentPage": 2,
    "totalPages": 10,
    "totalItems": 200,
    "itemsPerPage": 20,
    "hasNextPage": true,
    "hasPreviousPage": true
  },
  "links": {
    "self": "/users?page=2&limit=20",
    "first": "/users?page=1&limit=20",
    "prev": "/users?page=1&limit=20",
    "next": "/users?page=3&limit=20",
    "last": "/users?page=10&limit=20"
  }
}
```

#### Pagination Headers (Alternative):
Some APIs return pagination info in response headers:
```
X-Total-Count: 200
X-Page: 2
X-Per-Page: 20
Link: </users?page=1>; rel="first", </users?page=3>; rel="next"
```

**Problem Statement:**
> You're building a product catalog API. The database has 10,000 products. A client requests `GET /products`. What happens if you return all 10,000 at once?
> **Answer:** Memory overload, slow response, potential timeout. Solution: Default to 20-50 items per page and require pagination.

---

### 9.5 Request & Response Examples (Complete CRUD)

#### Create a User (POST)
```http
POST /users
Content-Type: application/json

{
  "name": "Bob",
  "email": "bob@example.com"
}
```
**Response (201 Created):**
```json
{
  "id": 43,
  "name": "Bob",
  "email": "bob@example.com",
  "createdAt": "2024-01-15T10:30:00Z"
}
```

#### Update a User (PUT - Full Replacement)
```http
PUT /users/43
Content-Type: application/json

{
  "name": "Robert",
  "email": "robert@example.com"
}
```
**Response (200 OK):**
```json
{
  "id": 43,
  "name": "Robert",
  "email": "robert@example.com"
}
```

#### Update a User (PATCH - Partial Update)
```http
PATCH /users/43
Content-Type: application/json

{
  "email": "newemail@example.com"
}
```
**Response (200 OK):**
```json
{
  "id": 43,
  "name": "Robert",
  "email": "newemail@example.com"
}
```

#### Delete a User
```http
DELETE /users/43
```
**Response (204 No Content):** *(empty body)*

#### Lifecycle Sequence Diagram
```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Database

    Client->>API: POST /users (JSON Data)
    API->>Database: INSERT User
    Database-->>API: Success (ID: 123)
    API-->>Client: 201 Created (Location: /users/123)

    Client->>API: GET /users/123
    API->>Database: SELECT * FROM Users WHERE ID=123
    Database-->>API: User Data
    API-->>Client: 200 OK (JSON Data)
```

---

## 10. OpenAPI Specification (OAS)
The OpenAPI Specification (formerly Swagger Specification) is an API description format for REST APIs.

### 10.1 Detailed Sections

#### 10.1.1 `openapi`
Specifies the version of the OpenAPI Specification being used.
```
openapi: 3.0.3
```

#### 10.1.2 `info`
Provides metadata about the API.
- `title`: The title of the API.
- `description`: A description of the API.
- `version`: The version of the API definition.

#### 10.1.3 `servers`
An array of Server Objects, which provide connectivity information to a target server.
```yaml
servers:
  - url: https://api.example.com/v1
    description: Production server
```

#### 10.1.4 `paths`
The available paths and operations for the API. This is the core of the document.
```yaml
paths:
  /users:
    get:
      summary: Returns a list of users.
      responses:
        '200':
          description: A JSON array of user names
```

#### 10.1.5 `components`
An element to hold various schemas for the specification.
- `schemas`: Reusable data models.
- `responses`: Reusable responses.
- `parameters`: Reusable operation parameters.
- `examples`: Reusable examples.
- `requestBodies`: Reusable request bodies.
- `headers`: Reusable headers.
- `securitySchemes`: Security definitions.

#### 10.1.6 `security`
A declaration of which security mechanisms can be used across the API.

#### 10.1.7 `tags`
A list of tags used by the specification with additional metadata.

**Interactive Exercise:**
> Create a minimal OpenAPI spec for a "To-Do" application with a single endpoint `GET /todos`.

### 10.2 Complete OpenAPI Example
Here's a full working example you can use as a template:

```yaml
openapi: 3.0.3
info:
  title: User Management API
  description: A simple API to manage users
  version: 1.0.0
  contact:
    name: API Support
    email: support@example.com

servers:
  - url: https://api.example.com/v1
    description: Production
  - url: https://staging-api.example.com/v1
    description: Staging

paths:
  /users:
    get:
      summary: List all users
      tags:
        - Users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: A paginated list of users
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/User'
                  pagination:
                    $ref: '#/components/schemas/Pagination'
    post:
      summary: Create a new user
      tags:
        - Users
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
      responses:
        '201':
          description: User created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          description: Validation error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /users/{userId}:
    get:
      summary: Get a user by ID
      tags:
        - Users
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: User details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '404':
          description: User not found

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        email:
          type: string
          format: email
        createdAt:
          type: string
          format: date-time

    CreateUserRequest:
      type: object
      required:
        - name
        - email
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 100
        email:
          type: string
          format: email

    Pagination:
      type: object
      properties:
        currentPage:
          type: integer
        totalPages:
          type: integer
        totalItems:
          type: integer

    Error:
      type: object
      properties:
        code:
          type: string
        message:
          type: string
        details:
          type: array
          items:
            type: object

  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - BearerAuth: []

tags:
  - name: Users
    description: User management operations
```

---

### 10.3 API Versioning Strategies
As your API evolves, you need a strategy to handle breaking changes without disrupting existing clients.

#### Strategy 1: URI Versioning (Most Common)
```
GET /v1/users
GET /v2/users
```
✅ **Pros:** Explicit, easy to understand, cache-friendly
❌ **Cons:** URL pollution, harder to sunset old versions

#### Strategy 2: Query Parameter Versioning
```
GET /users?version=1
GET /users?version=2
```
✅ **Pros:** Keeps URL clean
❌ **Cons:** Easy to forget, not cache-friendly

#### Strategy 3: Header Versioning
```http
GET /users
Accept: application/vnd.myapi.v1+json
```
Or using a custom header:
```http
GET /users
X-API-Version: 2
```
✅ **Pros:** Clean URLs, follows HTTP spec
❌ **Cons:** Hidden, harder to test in browser

#### Strategy 4: Content Negotiation (Media Type Versioning)
```http
GET /users
Accept: application/vnd.myapi+json; version=2
```

#### Versioning Comparison Table:
| Strategy | URL Example | Pros | Cons |
|----------|-------------|------|------|
| URI | `/v1/users` | Clear, cacheable | URL changes |
| Query Param | `/users?v=1` | Simple | Not RESTful |
| Header | `X-API-Version: 1` | Clean URL | Hidden |
| Media Type | `Accept: ...v1+json` | Follows spec | Complex |

**Recommendation:** Start with **URI versioning** - it's the most widely used and easiest to understand.

---

## 11. Error Response Format
A consistent error response structure helps clients handle errors gracefully.

### Standard Error Response Structure:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request data",
    "details": [
      {
        "field": "email",
        "issue": "Invalid email format"
      },
      {
        "field": "age",
        "issue": "Must be a positive integer"
      }
    ],
    "timestamp": "2024-01-15T10:30:00Z",
    "traceId": "abc123-def456"
  }
}
```

### Common Error Codes:
| HTTP Status | Error Code | When to Use |
|-------------|------------|-------------|
| 400 | `VALIDATION_ERROR` | Invalid input data |
| 400 | `MALFORMED_REQUEST` | JSON parsing error |
| 401 | `UNAUTHORIZED` | Missing/invalid auth token |
| 403 | `FORBIDDEN` | Valid auth, but no permission |
| 404 | `NOT_FOUND` | Resource doesn't exist |
| 409 | `CONFLICT` | Duplicate resource (e.g., email already exists) |
| 422 | `UNPROCESSABLE_ENTITY` | Business logic validation failed |
| 500 | `INTERNAL_ERROR` | Unexpected server error |

**Interactive Question:**
> A user tries to register with an email that already exists. What status code and error code should you return?
> **Answer:** 409 Conflict with `CONFLICT` error code.

---

## 12. Rate Limiting (429 Too Many Requests)
Protect your API from abuse by limiting how many requests a client can make.

### Rate Limit Headers:
```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1705320000
```

| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Max requests allowed in the window |
| `X-RateLimit-Remaining` | Requests remaining in current window |
| `X-RateLimit-Reset` | Unix timestamp when the limit resets |

### When Limit is Exceeded:
```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60

{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please retry after 60 seconds."
  }
}
```

**Problem Statement:**
> Your API allows 100 requests per minute. A client has made 100 requests in 30 seconds. What do you return for the 101st request?
> **Answer:** 429 with `Retry-After: 30` (seconds until reset).

---

## 13. CORS (Cross-Origin Resource Sharing)

CORS is a mechanism that allows restricted resources on a web page to be requested from another domain outside the domain from which the first resource was served.

> **Masterclass Available**: For a deep dive into CORS including theory, headers, and a hands-on laboratory with Python and HTML to simulate and fix CORS errors, please refer to the dedicated guide:
>
> 👉 **[CORS Masterclass](CORS_MASTERCLASS.md)**

---

## 14. API Documentation Tools
Good documentation is essential for API adoption.

### Popular Tools:

| Tool | Description |
|------|-------------|
| **Swagger UI** | Interactive API explorer from OpenAPI spec |
| **Redoc** | Clean, responsive documentation from OpenAPI |
| **Postman** | API testing + auto-generated documentation |
| **Stoplight** | API design + documentation platform |

### Auto-Generate from Code:
Many frameworks can generate OpenAPI specs from your code:
- **Java**: Springdoc OpenAPI, Swagger Core
- **Node.js**: swagger-jsdoc
- **Python**: FastAPI (built-in), Flask-RESTX

---

## 15. Testing & Hands-On Labs

For practical exercises, including a **curl Cheatsheet** and **HTTPBin Laboratory**, please refer to the separate guide:

👉 **[REST API Tools & Labs](REST_API_TOOLS_AND_LABS.md)**

This guide covers:
- Tools for testing (curl, Postman, etc.)
- A comprehensive curl cheatsheet
- 10 Hands-on exercises using HTTPBin
- Challenge scenarios

---

## 17. Practical Implementation (Java)

### 17.1 Simple REST Server (using `com.sun.net.httpserver`)
We will build a simple server that handles `GET` requests to `/api/hello`.

### 17.2 Simple REST Client (using `java.net.http.HttpClient`)
We will build a client to consume the endpoint we created.

---
End of Document

------------------------------------------------------------------------------------------------------------------------------------------------------
# REST API Design Lab

A hands-on workshop to practice identifying resources and designing REST APIs for real-world use cases.

---

## How to Approach API Design

Before designing any API, follow this process:

1. **Identify the Resources** (nouns) - What entities exist in the system?
2. **Define Relationships** - How are resources connected? (1-to-1, 1-to-many, many-to-many)
3. **Design Endpoints** - Map HTTP methods to operations on resources
4. **Plan Request/Response** - What data is sent and returned?

---

## Example 1: E-Commerce Platform (Explained)

### Use Case
Build an API for an online store where customers can browse products, add items to cart, and place orders.

### Step 1: Identify Resources

| Resource | Description |
|----------|-------------|
| **Products** | Items available for purchase |
| **Categories** | Product categories (Electronics, Clothing, etc.) |
| **Customers** | Registered users |
| **Cart** | Shopping cart for a customer |
| **Orders** | Placed orders |
| **Order Items** | Line items within an order |

### Step 2: Define Relationships

```mermaid
erDiagram
    Customer ||--o{ Order : places
    Customer ||--o| Cart : has
    Order ||--|{ OrderItem : contains
    Product ||--o{ OrderItem : "is in"
    Category ||--o{ Product : contains
    Cart ||--|{ CartItem : contains
    Product ||--o{ CartItem : "is in"
```

### Step 3: Design Endpoints

#### Products
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/products` | List all products (with pagination, filtering) |
| GET | `/products/{id}` | Get a specific product |
| POST | `/products` | Create a new product (admin) |
| PUT | `/products/{id}` | Update a product (admin) |
| DELETE | `/products/{id}` | Delete a product (admin) |
| GET | `/categories/{id}/products` | Get products in a category |

#### Cart
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/cart` | Get current user's cart |
| POST | `/cart/items` | Add item to cart |
| PATCH | `/cart/items/{productId}` | Update quantity |
| DELETE | `/cart/items/{productId}` | Remove item from cart |
| DELETE | `/cart` | Clear entire cart |

#### Orders
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/orders` | List user's orders |
| GET | `/orders/{id}` | Get order details |
| POST | `/orders` | Place a new order (checkout) |
| PATCH | `/orders/{id}/cancel` | Cancel an order |

### Step 4: Sample Request/Response

**POST /cart/items** - Add to Cart
```json
// Request
{
  "productId": "prod-123",
  "quantity": 2
}

// Response (201 Created)
{
  "cartId": "cart-456",
  "items": [
    {
      "productId": "prod-123",
      "name": "Wireless Headphones",
      "quantity": 2,
      "unitPrice": 79.99,
      "subtotal": 159.98
    }
  ],
  "total": 159.98
}
```

**POST /orders** - Place Order
```json
// Request
{
  "shippingAddress": {
    "street": "123 Main St",
    "city": "San Francisco",
    "zip": "94102"
  },
  "paymentMethod": "card_token_abc123"
}

// Response (201 Created)
{
  "orderId": "ord-789",
  "status": "PENDING",
  "total": 159.98,
  "estimatedDelivery": "2024-01-20",
  "links": {
    "self": "/orders/ord-789",
    "cancel": "/orders/ord-789/cancel"
  }
}
```

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| `/cart` instead of `/customers/{id}/cart` | Cart is implicit for authenticated user |
| `PATCH /orders/{id}/cancel` | Action endpoint for state change |
| Nested `/categories/{id}/products` | Natural hierarchy for browsing |

---

## Example 2: Library Management System (Exercise)

### Use Case
Build an API for a library where members can search books, borrow items, and manage their account.

### Step 1: Identify Resources
*Think about the entities involved in a library system.*

| Resource | Description |
|----------|-------------|
| ? | ? |
| ? | ? |
| ? | ? |

### Step 2: Define Relationships
*How do books, copies, and members relate to each other?*

### Step 3: Design Endpoints

#### Books & Copies
| Method | Endpoint | Description |
|--------|----------|-------------|
| ? | ? | ? |
| ? | ? | ? |

#### Loans
| Method | Endpoint | Description |
|--------|----------|-------------|
| ? | ? | ? |

### Step 4: Sample Request/Response
*Draft a JSON payload for borrowing a book.*

---

<details>
<summary>📖 Click to reveal Solution</summary>

### Solution: Library Management System

#### Resources Identified

| Resource | Description |
|----------|-------------|
| **Books** | Book titles in the library catalog |
| **Copies** | Physical copies of a book (a book can have multiple copies) |
| **Members** | Library members |
| **Loans** | Active/historical borrowing records |
| **Reservations** | Book reservations when all copies are out |

#### Relationships

```mermaid
erDiagram
    Book ||--|{ Copy : "has copies"
    Member ||--o{ Loan : borrows
    Copy ||--o{ Loan : "is loaned"
    Member ||--o{ Reservation : makes
    Book ||--o{ Reservation : "is reserved"
```

#### Endpoints

**Books & Copies**
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/books` | Search/list books (?q=python&available=true) |
| GET | `/books/{isbn}` | Get book details |
| GET | `/books/{isbn}/copies` | List copies of a book |
| GET | `/books/{isbn}/copies/{copyId}` | Get specific copy status |

**Loans**
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/members/{id}/loans` | Get member's active loans |
| POST | `/loans` | Borrow a book (create loan) |
| PATCH | `/loans/{id}/return` | Return a book |
| PATCH | `/loans/{id}/renew` | Extend loan period |

**Reservations**
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/members/{id}/reservations` | Get member's reservations |
| POST | `/reservations` | Reserve a book |
| DELETE | `/reservations/{id}` | Cancel reservation |

#### Sample Request/Response

**POST /loans** - Borrow a Book
```json
// Request
{
  "memberId": "mem-001",
  "copyId": "copy-123"
}

// Response (201 Created)
{
  "loanId": "loan-456",
  "book": {
    "isbn": "978-0134685991",
    "title": "Effective Java"
  },
  "copyId": "copy-123",
  "borrowedAt": "2024-01-15T10:00:00Z",
  "dueDate": "2024-01-29T23:59:59Z",
  "status": "ACTIVE"
}
```

**PATCH /loans/{id}/renew** - Renew Loan
```json
// Response (200 OK)
{
  "loanId": "loan-456",
  "renewalCount": 1,
  "maxRenewals": 2,
  "newDueDate": "2024-02-12T23:59:59Z"
}
```

#### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Separate `Book` and `Copy` | A book (title) can have multiple physical copies |
| `/loans/{id}/return` action | State change, not a full resource update |
| ISBN as book identifier | Standard identifier for books |
| Member nested under `/members/{id}/loans` | Loans belong to a member |

</details>

---

## Exercise: Design a Ride-Sharing API

### Use Case
Design an API for a ride-sharing service (like Uber/Ola) where passengers can request rides and drivers can accept them.

### Your Task

Think about the following scenarios:
- A passenger opens the app and requests a ride
- Nearby drivers see the request
- A driver accepts the ride
- The ride progresses through states (REQUESTED → ACCEPTED → IN_PROGRESS → COMPLETED)
- After the ride, both parties can rate each other
- Users can view ride history

### Step 1: Identify Resources

Fill in the resources you think are needed:

| Resource | Description |
|----------|-------------|
| ? | ? |
| ? | ? |
| ? | ? |
| ? | ? |
| ? | ? |

### Step 2: Define Relationships

> Draw or describe the relationships between your resources.

### Step 3: Design Endpoints

#### Rides
| Method | Endpoint | Description |
|--------|----------|-------------|
| ? | ? | ? |
| ? | ? | ? |
| ? | ? | ? |
| ? | ? | ? |

#### Drivers
| Method | Endpoint | Description |
|--------|----------|-------------|
| ? | ? | ? |
| ? | ? | ? |

#### Ratings
| Method | Endpoint | Description |
|--------|----------|-------------|
| ? | ? | ? |

### Step 4: Sample Request/Response

Design the request/response for:
1. Requesting a ride
2. Driver accepting a ride
3. Completing a ride and submitting a rating

---

<details>
<summary>📖 Click to reveal Solution</summary>

### Solution: Ride-Sharing API

#### Resources Identified

| Resource | Description |
|----------|-------------|
| **Passengers** | Users who request rides |
| **Drivers** | Users who provide rides |
| **Vehicles** | Cars registered by drivers |
| **Rides** | Individual ride requests/trips |
| **Ratings** | Reviews given after rides |
| **Locations** | Pickup/dropoff coordinates |

#### Relationships

```mermaid
erDiagram
    Passenger ||--o{ Ride : requests
    Driver ||--o{ Ride : accepts
    Driver ||--|| Vehicle : owns
    Ride ||--o{ Rating : has
    Passenger ||--o{ Rating : gives
    Driver ||--o{ Rating : receives
```

#### Endpoints

**Rides**
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/rides` | Request a new ride |
| GET | `/rides/{id}` | Get ride details/status |
| GET | `/passengers/{id}/rides` | Get passenger's ride history |
| GET | `/drivers/{id}/rides` | Get driver's ride history |
| PATCH | `/rides/{id}/accept` | Driver accepts ride |
| PATCH | `/rides/{id}/start` | Driver starts the ride |
| PATCH | `/rides/{id}/complete` | Complete the ride |
| PATCH | `/rides/{id}/cancel` | Cancel the ride |

**Drivers**
| Method | Endpoint | Description |
|--------|----------|-------------|
| PATCH | `/drivers/{id}/status` | Set driver online/offline |
| GET | `/drivers/{id}/nearby-rides` | Get available ride requests |

**Ratings**
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/rides/{id}/ratings` | Submit rating for a ride |
| GET | `/drivers/{id}/ratings` | Get driver's ratings |

#### Sample Requests

**POST /rides** - Request a Ride
```json
// Request
{
  "pickupLocation": {
    "lat": 12.9716,
    "lng": 77.5946,
    "address": "MG Road, Bangalore"
  },
  "dropoffLocation": {
    "lat": 12.9352,
    "lng": 77.6245,
    "address": "Koramangala, Bangalore"
  },
  "rideType": "STANDARD"
}

// Response (201 Created)
{
  "rideId": "ride-001",
  "status": "REQUESTED",
  "estimatedFare": 250.00,
  "estimatedDuration": "18 mins",
  "estimatedDistance": "8.5 km"
}
```

**PATCH /rides/{id}/accept** - Driver Accepts
```json
// Request
{
  "driverId": "driver-123"
}

// Response (200 OK)
{
  "rideId": "ride-001",
  "status": "ACCEPTED",
  "driver": {
    "id": "driver-123",
    "name": "Ravi Kumar",
    "rating": 4.8,
    "vehicle": {
      "model": "Swift Dzire",
      "plateNumber": "KA-01-AB-1234"
    }
  },
  "eta": "3 mins"
}
```

**POST /rides/{id}/ratings** - Submit Rating
```json
// Request
{
  "rating": 5,
  "comment": "Great ride, very professional driver!",
  "ratedBy": "passenger"
}

// Response (201 Created)
{
  "ratingId": "rating-789",
  "rideId": "ride-001",
  "rating": 5,
  "createdAt": "2024-01-15T15:30:00Z"
}
```

</details>

---

## Design Checklist

Use this checklist when designing any REST API:

- [ ] Resources are **nouns**, not verbs
- [ ] Endpoints use **plural** names (`/users`, not `/user`)
- [ ] Relationships are reflected in **nested URLs** where appropriate
- [ ] HTTP methods match operations (GET=read, POST=create, etc.)
- [ ] **Pagination** is considered for list endpoints
- [ ] **Filtering/Sorting** uses query parameters
- [ ] Status codes are appropriate (201 for create, 204 for delete, etc.)
- [ ] Error responses are consistent
- [ ] HATEOAS links are provided where useful

---

## Additional Practice Scenarios

Try designing APIs for these systems:

1. **Hotel Booking System** - Hotels, Rooms, Reservations, Guests
2. **Food Delivery App** - Restaurants, Menu Items, Orders, Delivery Partners
3. **Social Media Platform** - Users, Posts, Comments, Likes, Followers
4. **Online Learning Platform** - Courses, Lessons, Enrollments, Progress
5. **Banking System** - Accounts, Transactions, Beneficiaries, Statements

------------------------------------------------------------------------------------------------------------------------------------------------------
# REST API Tools & Labs

This guide provides practical tools and exercises to master REST API testing and interaction.

---

## 1. Testing REST APIs

### Tools for Testing:

| Tool | Use Case |
|------|----------|
| **curl -k** | Command-line testing |
| **Postman** | GUI-based testing with collections |
| **Insomnia** | Lightweight alternative to Postman |
| **HTTPie** | Human-friendly curl -k alternative |

### curl -k Cheatsheet:

> 💡 **Tip:** Use `-v` (verbose) to see request/response headers for debugging!

```bash
# GET request (verbose to see headers)
curl -k -v -X GET "https://reqres.in/api/users"

# GET with headers
curl -k -v -X GET "https://reqres.in/api/users" \
  -H "Authorization: Bearer YOUR_TOKEN"

# POST with JSON body
curl -k -v -X POST "https://reqres.in/api/users" \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "alice@example.com"}'

# PUT (update)
curl -k -v -X PUT "https://reqres.in/api/users/42" \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice Updated"}'

# DELETE
curl -k -v -X DELETE "https://reqres.in/api/users/42"

# See response headers only (use -i instead of -v for cleaner output)
curl -k -i "https://reqres.in/api/users"

# Follow redirects
curl -k -v -L "https://httpbin.org/redirect-to?url=https://www.google.com"
```

### ⚠️ Windows (PowerShell/CMD) Users:
Single quotes don't work the same on Windows! Use escaped double quotes instead:

```powershell
# POST with JSON body (Windows)
curl -k -v -X POST "https://reqres.in/api/users" -H "Content-Type: application/json" -d "{\"name\": \"Alice\", \"email\": \"alice@example.com\"}"

# PUT (Windows)
curl -k -v -X PUT "https://reqres.in/api/users/42" -H "Content-Type: application/json" -d "{\"name\": \"Alice Updated\"}"
```

**Alternative: Use a JSON file**
```powershell
# Create data.json with your JSON, then:
curl -k -v -X POST "https://reqres.in/api/users" -H "Content-Type: application/json" -d @data.json
```

| Shell | JSON Quoting |
|-------|--------------|
| Linux/Mac (bash) | `'{"key": "value"}'` |
| Windows (PowerShell) | `"{\"key\": \"value\"}"` |

**Interactive Exercise:**
> Write a curl -k command to create a new product with `name: "Laptop"` and `price: 999.99`.
> **Answer (Linux/Mac):**
> ```bash
> curl -k -X POST "https://dummyjson.com/products/add" \
>   -H "Content-Type: application/json" \
>   -d '{"name": "Laptop", "price": 999.99}'
> ```
> **Answer (Windows):**
> ```powershell
> curl -k -X POST "https://dummyjson.com/products/add" -H "Content-Type: application/json" -d "{\"name\": \"Laptop\", \"price\": 999.99}"
> ```

---

## 2. Hands-On Exercises with HTTPBin
[httpbin.org](https://httpbin.org) is a free public API for testing HTTP requests. Use it to practice everything you've learned!

### What is HTTPBin?
HTTPBin echoes back whatever you send it, making it perfect for learning and debugging.

### Exercise 1: Basic GET Request
```bash
curl -k -v -X GET "https://httpbin.org/get"
```
**What to observe:** The `-v` flag shows request/response headers, origin IP, and URL.

---

### Exercise 2: GET with Query Parameters
```bash
curl -k -v -X GET "https://httpbin.org/get?name=Alice&role=developer"
```
**Task:** Find the `args` object in the response. What does it contain?

---

### Exercise 3: POST with JSON Body
```bash
curl -k -v -X POST "https://httpbin.org/post" \
  -H "Content-Type: application/json" \
  -d '{"username": "john", "email": "john@example.com"}'
```
**Task:** Find your JSON data in the `json` field of the response.

---

### Exercise 4: Custom Headers
```bash
curl -k -v -X GET "https://httpbin.org/headers" \
  -H "Authorization: Bearer my-secret-token" \
  -H "X-Custom-Header: HelloWorld"
```
**Task:** Verify your custom headers appear in the response.

---

### Exercise 5: HTTP Methods
Try different methods and observe the responses:
```bash
# PUT
curl -k -v -X PUT "https://httpbin.org/put" -d "data=updated"

# PATCH
curl -k -v -X PATCH "https://httpbin.org/patch" -d "field=patched"

# DELETE
curl -k -v -X DELETE "https://httpbin.org/delete"
```

---

### Exercise 6: Status Codes
HTTPBin can return any status code you want:
```bash
# Get a 404 response
curl -k -i "https://httpbin.org/status/404"

# Get a 500 response
curl -k -i "https://httpbin.org/status/500"

# Get a 201 response
curl -k -i "https://httpbin.org/status/201"
```
**Task:** Try status codes 200, 301, 401, 403, 429, and 503. Observe the responses.

---

### Exercise 7: Response Headers
See custom response headers:
```bash
curl -k -i "https://httpbin.org/response-headers?X-Custom=MyValue&Cache-Control=no-cache"
```

---

### Exercise 8: Delayed Response (Simulating Slow APIs)
```bash
# Wait 3 seconds before response
curl -k -v "https://httpbin.org/delay/3"
```
**Use case:** Test timeout handling in your client code.

---

### Exercise 9: Basic Authentication
```bash
curl -k -v -u "myuser:mypassword" "https://httpbin.org/basic-auth/myuser/mypassword"
```
**Task:** Try with wrong credentials and observe the 401 response.

---

### Exercise 10: Redirects
```bash
# Follow redirects
curl -k -v -L "https://httpbin.org/redirect/3"

# See redirect without following
curl -k -v -i "https://httpbin.org/redirect/1"
```

---

### Challenge Exercises:

**Challenge 1:** Send a POST request to `https://httpbin.org/post` with:
- Header: `Content-Type: application/json`
- Header: `Authorization: Bearer abc123`
- Body: `{"product": "Laptop", "price": 999}`

<details>
<summary>Solution</summary>

```bash
curl -k -v -X POST "https://httpbin.org/post" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer abc123" \
  -d '{"product": "Laptop", "price": 999}'
```
</details>

**Challenge 2:** Make a request that returns a 429 status code and includes a `Retry-After` header.

<details>
<summary>Solution</summary>

```bash
curl -k -i "https://httpbin.org/status/429"
```
</details>

**Challenge 3:** Use HTTPBin to test what happens when a server takes 5 seconds to respond.

<details>
<summary>Solution</summary>

```bash
curl -k -v "https://httpbin.org/delay/5"
```
</details>

---

### HTTPBin Endpoints Reference:

| Endpoint | Description |
|----------|-------------|
| `/get` | Returns GET data |
| `/post` | Returns POST data |
| `/put` | Returns PUT data |
| `/patch` | Returns PATCH data |
| `/delete` | Returns DELETE data |
| `/status/{code}` | Returns given status code |
| `/headers` | Returns request headers |
| `/ip` | Returns origin IP |
| `/user-agent` | Returns user-agent |
| `/delay/{n}` | Delays response by n seconds |
| `/basic-auth/{user}/{pass}` | Tests HTTP Basic Auth |
| `/redirect/{n}` | Redirects n times |
| `/cookies` | Returns cookies |
| `/cookies/set?name=value` | Sets cookies |

------------------------------------------------------------------------------------------------------------------------------------------------------
<?xml version="1.0" encoding="UTF-8"?>
<module type="JAVA_MODULE" version="4">
  <component name="NewModuleRootManager" inherit-compiler-output="true">
    <exclude-output />
    <content url="file://$MODULE_DIR$">
      <sourceFolder url="file://$MODULE_DIR$/src" isTestSource="false" />
    </content>
    <orderEntry type="inheritedJdk" />
    <orderEntry type="sourceFolder" forTests="false" />
  </component>
</module>
------------------------------------------------------------------------------------------------------------------------------------------------------

openapi: 3.0.3
info:
  title: User Management API
  description: A simple API to manage users
  version: 1.0.0
  contact:
    name: API Support
    email: support@example.com

servers:
  - url: https://api.example.com/v1
    description: Production
  - url: https://staging-api.example.com/v1
    description: Staging

paths:
  /users:
    get:
      summary: List all users
      tags:
        - Users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: A paginated list of users
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/User'
                  pagination:
                    $ref: '#/components/schemas/Pagination'
    post:
      summary: Create a new user
      tags:
        - Users
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
      responses:
        '201':
          description: User created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          description: Validation error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /users/{userId}:
    get:
      summary: Get a user by ID
      tags:
        - Users
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: User details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '404':
          description: User not found

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        email:
          type: string
          format: email
        createdAt:
          type: string
          format: date-time

    CreateUserRequest:
      type: object
      required:
        - name
        - email
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 100
        email:
          type: string
          format: email

    Pagination:
      type: object
      properties:
        currentPage:
          type: integer
        totalPages:
          type: integer
        totalItems:
          type: integer

    Error:
      type: object
      properties:
        code:
          type: string
        message:
          type: string
        details:
          type: array
          items:
            type: object

  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - BearerAuth: []

tags:
  - name: Users
    description: User management operations