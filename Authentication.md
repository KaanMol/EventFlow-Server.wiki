# Authentication
## Receive access token

```mermaid
    sequenceDiagram
        actor User;
        User->>+App: Request login
        App->>App: Generate Code Verifier and Code Challenge
        App->>-AuthProvider: Authorization Code request + Code Challenge to /authorize
        AuthProvider-->>User: Redirect to /login
        User->>AuthProvider: Authenticate and concent to scopes
        AuthProvider->>App: Authorization Code
        App->>+AuthProvider: Authorization Code + Code Verifier to /token
        AuthProvider->>AuthProvider: Validate Challenge and Code Verifier
        AuthProvider-->>-User: Access Token and Refresh Token
        User->>API: Request protected resource with Access Token
        API-->>User: Response
        
        
```