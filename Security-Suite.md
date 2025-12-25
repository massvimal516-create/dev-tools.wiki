# Security Suite

A collection of client-side cryptography and security analysis tools. **Note**: All operations happen in your browser; no data is sent to any server.

## Hash Generator
Generate cryptographic hashes for text integrity verification.
*   **Supported Algorithms**: SHA-256, SHA-1, MD5.
*   **Usage**: Enter text, click the algorithm button, and copy the output hash.

## Password Strength
Analyzes a password string and gives feedback on its complexity.
*   Type a password to see a visual "Weak" to "Strong" indicator.

## JWT Decoder
Decodes **JSON Web Tokens** (JWT) to read their payload (claims) without verifying the signature.
*   **Usage**: Paste your `ey...` token to see the header and payload data (like `sub`, `exp`, `iat`).