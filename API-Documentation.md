# API Documentation

## Authentication & Authorization

For authentication, we use **public-key cryptography**.
Each user has a unique key pair (private and public key) generated when they create an account.
The private key is securely stored client-side, while the server stores only the public key.

The authentication process follows these steps:

The server issues a **one-time challenge** to the client.
The client **signs the challenge** using their private key.
The client sends the **signed challenge** back to the server.
The server verifies the signature using the user's **public key**.
If valid, the user is authenticated.
To prevent replay attacks:

Challenges **expire after a short time**.
All communication is **encrypted** using TLS (HTTPS).

<div align="center">

```mermaid
flowchart TD
    A(User's Private Key) -->|Signs| B(Signed Challenge)
    C(Server) -->|Issues| D(One-Time Challenge)
    B -->|Sends Back| C
    E(User's Public Key) -->|Verifies| C
    C -->|Authentication Successful| F(Access Granted)
```

</div>


## Endpoints Reference

For a complete overview of our API specification,
see [the openAPI YAML file](https://github.com/SELab-2/Dwengo-2/blob/development/backend/api/openapi.yml).
You can view this file through a [Swagger-like extension in VSCode](https://github.com/42Crunch/vscode-openapi#readme).
