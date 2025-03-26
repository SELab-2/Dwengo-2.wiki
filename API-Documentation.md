# API Documentation

## URL Structure

### Discovery

Each resource always has a single endpoint for fetching the resource data without any context or parent. If additional information is needed then this can be done through the query parameters in order to not use a body for `GET` requests.

- `GET` `/<resource>/:id` + **Optional[**`?<arg>=<value>&...`**]**

Discovery will still be done through the (optional) parent context endpoints.

- `GET` **Optional[**`/<context>/:idParent`**]** + `/<resource>` + **Optional[**`?<arg>=<value>&...`**]**

### Manipulation

Aside from discovery data manipulation endpoints also follow a generic structure.

- **[**`PATCH` | `DELETE`**]** **Optional[**`/<context>/:idParent`**]** + `/<resource>/:id` + **Optional[**`?<arg>=<value>&...`**]** + **Optional[**`Body`**]**

- **[**`POST` | `DELETE`**]** **Optional[**`/<context>/:idParent`**]** + `/<resource>` + **Optional[**`?<arg>=<value>&...`**]** + **Optional[**`Body`**]**
  - **Note:** `DELETE` here can be used to remove multiple (up to all) resources of the collection in one request

### Contexts

Contexts are either composites of other resources or services/namespaces that provide contextual operations such as contextual collections or service endpoints.

**Examples:**
- /context=`assignments`/idParent=`<assignment-uuid>`
- /context=`institutions`/idParent=`ugent`
- /context=`dbservices`/idParent=`search`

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
