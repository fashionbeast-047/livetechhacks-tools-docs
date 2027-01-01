# Inspecting JSON Web Tokens (JWT) Safely

JSON Web Tokens (JWTs) are widely used for stateless authentication and API authorization across modern web applications. When debugging an expired session or an unexpected `401 Unauthorized` response, inspecting the token structure is often the quickest way to isolate missing or expired claims.

## Understanding the Three Segments

As defined in [IETF RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519), a compact JWT contains three dot-separated Base64URL-encoded sections:

1. **Header:** Identifies the token type (`JWT`) and signing algorithm (`HS256`, `RS256`, or `ES256`).
2. **Payload:** Contains claims such as issuer (`iss`), subject (`sub`), audience (`aud`), issued-at (`iat`), and expiration (`exp`) formatted as standard JSON per [IETF RFC 8259](https://datatracker.ietf.org/doc/html/rfc8259).
3. **Signature:** Verifies integrity on the server using the appropriate secret or public key. Decoding a JWT never validates its signature by itself.

## Security Best Practices

* **Decode locally when possible:** Production tokens may carry user identifiers, roles, or email addresses. Avoid pasting active session credentials into servers that log request payloads.
* **Verify signatures server-side:** Never trust decoded claims for access control until the cryptographic signature and `exp`/`iss`/`aud` claims are verified on your backend.
* **Use short lifetimes:** Short-lived access tokens paired with rotated refresh tokens reduce exposure if a client credential is intercepted.

## Helpful Utility

When you need to inspect a sample or non-production token's header and payload directly inside your browser without uploading credentials, you can test it with this client-side [JWT decoder](https://www.livetechhacks.com/tools/jwt-decoder/).

*Educational developer reference. Independent documentation maintained for debugging JWT payloads safely.*
