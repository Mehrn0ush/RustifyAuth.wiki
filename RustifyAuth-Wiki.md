# Welcome to the **RustifyAuth** Wiki!

This project is an authentication and authorization server library based on OAuth 2.0 and OAuth 2.1, written in Rust. The goal is to provide developers with an extensible, secure, and scalable solution for managing OAuth flows with advanced security features.

## Overview

RustifyAuth is a modular OAuth 2.0 and OAuth 2.1-compliant authentication library that enables developers to implement authorization flows such as Authorization Code with PKCE, Client Credentials, Refresh Token, and more. The library is designed for production environments with a focus on performance and security.

---

## Getting Started

### Prerequisites

- Rust (latest stable version)
- Cargo (Rust's package manager)
- OpenSSL (for handling encryption)

You can install Rust from the official website: [Install Rust](https://www.rust-lang.org/tools/install).

### Installation

To add RustifyAuth to your project, include it in your `Cargo.toml` file:

```toml
[dependencies]
rustify-auth = "0.1"
```

Then, run ``cargo build`` to install the necessary dependencies.

Setting Up the Project
After installation, you can start by configuring your environment, token store, and setting up routes. Refer to the [Configuration](https://github.com/Mehrn0ush/RustifyAuth/wiki/Configuration) section for more details.


***

Features
OAuth 2.0 & OAuth 2.1 Support: Full compliance with RFC 6749 (OAuth 2.0) and draft specifications of OAuth 2.1.
PKCE Support: Proof Key for Code Exchange, providing enhanced security for public clients.
Token Management: In-memory and pluggable token stores for managing access and refresh tokens.
Rate Limiting: Protect endpoints from abuse.
Advanced Security: Quantum-resistant signing algorithms (Dilithium, Falcon), MFA support, and CSRF protection.
JWT Handling: JSON Web Token (JWT) generation, signing, and verification.
Pluggable Architecture: Easily replace storage backends or extend with new features.
Actix Web Integration: Built-in integration with Actix Web for easy route management.
Supported Grant Types
RustifyAuth supports multiple grant types to comply with OAuth 2.0/2.1 specifications. The currently supported grant types include:


***

Authorization Code with PKCE
Client Credentials
Refresh Token
Device Flow
Extension Grants
In the future, we plan to add additional flows based on community needs.

***

Configuration
Environment Variables
RustifyAuth uses a `.env` file to handle sensitive data like secrets and tokens. Example `.env` file:
```
JWT_SECRET=mysecret
TOKEN_EXPIRATION=3600
DATABASE_URL=postgres://user:password@localhost/dbname

```
Token Store Configuration
By default, RustifyAuth uses an in-memory token store. For production, it is recommended to use a persistent store (e.g., Redis, PostgreSQL). Here's an example of setting up an in-memory token store:
```
let token_store = InMemoryTokenStore::new();
```
JWT Configuration
Ensure you configure your JWT with appropriate signing algorithms and keys. You can use RSA/ECC or even quantum-resistant algorithms such as Dilithium or Falcon for advanced use cases.


***

Endpoints
Authorization Endpoint (Authorization Code Flow)

Route: /authorize
Method: GET
Description: Initiates the OAuth Authorization Code flow.
Token Endpoint

Route: /token
Method: POST
Description: Exchanges authorization codes for access or refresh tokens.
Revocation Endpoint

Route: /revoke
Method: POST
Description: Revokes tokens (both access and refresh tokens).
Introspection Endpoint

Route: /introspect
Method: POST
Description: Validates access tokens.
Refer to the full [API Documentation](https://github.com/Mehrn0ush/RustifyAuth/wiki/API-Documentation) for more details on endpoint usage.

***

Usage
Here’s a quick example to set up an OAuth2 Authorization Code Flow with PKCE:
```
use rustify_auth::token_store::InMemoryTokenStore;
use rustify_auth::endpoints::{authorize, token};

fn main() {
    let token_store = InMemoryTokenStore::new();

    HttpServer::new(move || {
        App::new()
            .app_data(web::Data::new(token_store.clone()))
            .route("/authorize", web::get().to(authorize))
            .route("/token", web::post().to(token))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await;
}

```
For more detailed examples and advanced usage, visit the [Examples](https://github.com/Mehrn0ush/RustifyAuth/wiki/Examples) page.

***

Testing
RustifyAuth comes with a comprehensive suite of tests to ensure the functionality of various components.

Running Tests
To run the tests, use the following command:
```
cargo test

```

Example Tests
test_revoke_token_with_hint: Tests token revocation with the token_type_hint parameter.
test_revoke_token_invalid: Tests the behavior when an invalid token is provided for revocation.
test_update_client: Ensures that client metadata is updated correctly.
You can refer to the full test suite in the /tests directory.