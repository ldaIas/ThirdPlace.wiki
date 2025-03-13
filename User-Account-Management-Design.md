# Driving Issue

ThirdPlace faces a unique challenge in that all services are hosted by volunteers. This means that all the resources are located on the volunteer's machine. If we were to package the credentials to the database with the service download, then malicious volunteers could change user data. Additionally, because of the decentralized nature, there is really no room or resources for a cloud database with externally hosted credentials. This lead to the philosophy that users will _literally_ own their data, and only active authenticated users can make changes to data, and only to their data.

### User Profile Requirements

To ensure a secure and decentralized authentication system for ThirdPlace, the following requirements must be met:

1. **Cross-Instance Login:** Users must be able to create an account on one instance and log in to any other instance without requiring a centralized authentication server.

2. **Authenticated Sessions:** Users must be authenticated when logged into an instance to ensure secure access to their data and interactions within the application.

3. **Data Integrity:** Users must not be able to modify their profile data outside of the application. All modifications should occur through authorized application mechanisms to prevent tampering.

4. **Identity Protection:** No unauthorized entity should be able to assume a valid user identity. This includes preventing impersonation, unauthorized account takeovers, and identity forgery.

These requirements serve as the foundation for designing a decentralized identity system that maintains both security and usability for ThirdPlace users.

---

### Authentication Approach

To meet these requirements, the authentication system will function as follows:

1. **User Account Creation:**
   - When a user creates an account on an instance, a unique user profile is generated.
   - A key pair (public/private) is created for the user.
   - The instance signs the user’s public key and stores it in its local database along with a user record.
   - The private key is encrypted and provided to the user, who is responsible for storing it securely.

2. **User Login Process:**
   - The user presents their encrypted identity file, which contains their signed public key and other profile data.
   - The client decrypts the identity file locally using the user’s private key.
   - The client generates a signed authentication request and sends it to the instance.
   - The instance verifies the signature against the stored public key and, if valid, grants an authenticated session.

3. **Securing User Data:**
   - User data modifications can only occur through authenticated requests.
   - Each instance implements row-level security in the database to prevent unauthorized changes.
   - The identity file includes a cryptographic signature to verify data integrity. This prevents tampering since modifying the data would require access to the original signing key.
   - The data signature is created using the user’s private key upon account creation and is validated against the stored public key during login.
   - If any part of the user profile data is altered outside of authorized channels, the signature verification will fail, preventing unauthorized modifications.

4. **Preventing Identity Forgery:**
   - Each instance verifies that the user identity is valid by checking the signature against the stored public key.
   - Expired or revoked identities are rejected.

# Potential Challenges and Possible Approaches

There are challenges with having user managed records, of course. Outlined here are a few considerations, along with intentionally vague resolutions. These will likely require further designs and enhancements.

##  Key Loss & Recovery

If a user loses their private key, they will be unable to authenticate.

### Potential Resolution

A key recovery mechanism must be considered, possibly using multi-party recovery or a backup key stored securely.

##   Replay Attacks & Session Hijacking

If an authentication request is intercepted and replayed, an attacker might impersonate a user.

### Potential Resolution

Use one-time tokens or timestamps in authentication requests to mitigate this risk.

##   Man-in-the-Middle (MITM) Attacks

If an attacker intercepts user credentials or encrypted data, they could attempt to tamper with authentication.

### Potential Resolution

Enforce TLS for all communications and consider end-to-end encryption for sensitive data.

##   Key Rotation & Compromise Handling

If a user’s private key is compromised, they need a way to revoke it and issue a new one.

### Potential Resolution

Implement a key revocation mechanism that does not rely on a centralized authority.

## User Experience & Complexity

Expecting users to store and manage their encrypted identity file and private key may be a barrier.

### Potential Resolution

Providing a user-friendly way to manage credentials (e.g, QR codes?) could improve usability.

# Real Solution

Talking with ChatGPT, it mentioned [Decentralized Identifiers](https://www.w3.org/TR/did-1.0/) (DIDs). These should perfectly suite our needs.
To implement the DID, I am thinking of using the [Hyperledger Indy](https://lf-hyperledger.atlassian.net/wiki/spaces/indy/overview) project. This should provide the decentralized ledger toolkit we need to create a ThirdPlace decentralized ledger.

After further investigation, I think it would be easiest to implement Hyperledger Aries using [ACA-Py](https://github.com/openwallet-foundation/acapy). We will need to ship python but we were doing that anyway for the small client server. However this just starts an instance, which can be connected to via HTTP REST requests.