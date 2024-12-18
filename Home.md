The security mechanism implemented in your application uses OAuth2 and JWT (JSON Web Tokens) to provide a secure way to authenticate and authorize requests. Below is a step-by-step explanation of how the security configuration works, involving the relevant files and configurations you provided.


---

Step-by-Step Explanation


---

1. Client Authentication

Files Involved:

application.yml (e.g., oauthproxy-test/application.yml)

clientIdSecret configuration


Purpose:

The application uses a clientId and clientSecret to authenticate itself with the OAuth2 server and request an access token.



How It Works:

The clientId (e.g., 82080358-6738-4147-8607-9c643b3ac78d) uniquely identifies the application.

The clientSecret is a password-like credential used to authenticate the application with the OAuth2 server.

These credentials are sent to the OAuth2 server’s token endpoint (configured in oauthServer.url) to obtain an access token.



---

2. Obtaining an Access Token

Files Involved:

oauthproxy-test/application.yml

OAuth2 server token URL (e.g., https://intra-client-api-pre.santanderuk.pre.corp/sanuk/internal/behavioural-scoring-enquiry-oauth2-server/v1/oauth2/token)


Purpose:

The application sends the clientId and clientSecret to the OAuth2 server to request an access token.



How It Works:

The application sends a POST request to the OAuth2 server token URL:

POST /oauth2/token

The request includes:

clientId

clientSecret

scope (e.g., behavioural-scoring or retail-switcher)


The OAuth2 server validates the credentials and issues an access token (a JWT).



---

3. Access Token

Files Involved:

application.yml

jwks/keys.json


Purpose:

The issued access token is a JWT that contains claims (metadata) about the user or application and is used to authorize requests.



How It Works:

The token is a signed JWT. For example:

{
  "iss": "https://intra-client-api-pre.santanderuk.pre.corp",
  "aud": "behavioural-scoring",
  "exp": 1690000000,
  "sub": "82080358-6738-4147-8607-9c643b3ac78d",
  ...
}

Key JWT Claims:

iss (Issuer): Identifies the token's issuer (the OAuth2 server).

aud (Audience): Specifies the target service for the token (e.g., behavioural-scoring or retail-switcher).

exp (Expiration): Defines the token's expiry time.


The token is signed with a private key by the OAuth2 server to prevent tampering.



---

4. Token Validation

Files Involved:

jwks/keys.json

application.yml (e.g., serenity.security.keyprovider)


Purpose:

The resource server (your application) validates the incoming access token to ensure it's authentic and issued by the correct OAuth2 server.



How It Works:

When a request comes to the Switcher service, the token is extracted from the Authorization header:

Authorization: Bearer <JWT>

The application uses the JWKS (JSON Web Key Set) file to validate the token's signature.

The public key from jwks/keys.json is used to verify the JWT signature.

The kid (Key ID) in the JWT header is matched with the kid in the JWKS file to select the correct key.




---

5. Audience Validation

Files Involved:

application.yml (e.g., serenity.security.audience)


Purpose:

Ensures that the token is meant for the Switcher service.



How It Works:

The application checks the aud (Audience) claim in the token.

The value in the aud claim must match the audience configured in application.yml (e.g., retail-switcher).

If the aud claim doesn’t match, the token is rejected.



---

6. Access Control

Files Involved:

application.yml (e.g., security.ignored, permit-all-paths)


Purpose:

Specifies which endpoints require authentication and which are open to all requests.



How It Works:

Paths like /public/ or /swagger-ui.html can be excluded from authentication using security.ignored or permit-all-paths.

For protected endpoints, the application validates the token and checks if the token has sufficient permissions (defined by the scope).



---

7. Error Handling

Files Involved:

Logs (logging.level: DEBUG)


Purpose:

Debugging authentication or authorization issues.



How It Works:

If a token is invalid (e.g., expired, signature mismatch, incorrect audience), the application logs an error and returns a 401 Unauthorized or 403 Forbidden response.



---

Summary of Files and Configurations

1. application.yml

Defines key security configurations:

clientIdSecret for client credentials.

oauthServer for token retrieval.

serenity.security.audience for token audience validation.

serenity.security.keyprovider for JWT validation.

security.ignored for open paths.




2. jwks/keys.json

Contains public keys used to verify JWT signatures.



3. Token Flow

Client authenticates using clientId and clientSecret.

Access token (JWT) is issued.

Application validates the token's signature and claims before granting access.





---

End-to-End Request Flow

1. Client Request to OAuth2 Server:

The client sends its credentials (clientId and clientSecret) to the token endpoint (/oauth2/token) to obtain a JWT.



2. Client Request to Resource Server (Switcher):

The client sends the JWT in the Authorization header to the Switcher service.



3. Token Validation:

The Switcher service:

Extracts the token.

Verifies the token's signature using the JWKS.

Checks the token’s aud claim against the configured audience (retail-switcher).




4. Grant Access:

If the token is valid, the service processes the request.

If the token is invalid, the request is rejected.





---

This setup ensures secure communication between the client, OAuth2 server, and the resource server while validating tokens for integrity, authenticity, and intended use.


