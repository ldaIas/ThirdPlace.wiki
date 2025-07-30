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

To meet these requirements, the authentication system will adopt the [KILT](https://www.kilt.io/) protocol. KILT is a parachain on the Polkadot network meant for identity management. Users will create a profile which will create a KILT account or use their existing KILT account.

[KILT](https://www.kilt.io/) is a decentralized Identity management solution. It fits in nicely with the project's goals of being decentralized. Additionally, it allows users to carry the identity information with them into other platforms that may use the protocol.
The paradigm is that, unlike centralized identity, our system has no idea who the user is, only that they are valid on the blockchain. We can validate their actions but we have no control over their data.