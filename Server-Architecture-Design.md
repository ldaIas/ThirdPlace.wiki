# Scaling ThirdPlace: A Community-Driven Approach

## The Challenge

One of the biggest challenges we face in scaling ThirdPlace is the lack of centralized resources. As a free and open-source project (FOSS) with no revenue model, relying on expensive cloud services for hosting is simply not feasible. At the same time, it is impractical for a single individual to host the entire network on personal hardware, no matter how powerful.

## Our Approach: A Community-Powered Network

ThirdPlace is built on the idea that communities should shape their own spaces, both in the real world and online. Rather than relying on centralized servers controlled by a single entity, we empower community members to host their own ThirdPlace instances. This decentralized approach mirrors how real-world third places—like cafes, parks, and community centers—are maintained by the people who use them.

To support this vision, we provide a release package that allows anyone to set up a ThirdPlace server on their own machine. Each independently hosted instance is responsible for a set of community spaces—geo-locked chat rooms where people can connect and interact. Every instance also maintains its own database, ensuring data is locally controlled rather than stored in a monolithic system.

Because each service is independently operated, users who wish to move between ThirdPlace instances must explicitly migrate their accounts. This ensures that communities retain autonomy while giving users the flexibility to find and participate in the spaces that best fit their needs.

By distributing the responsibility of hosting, we create a resilient, community-driven network that thrives without dependence on centralized infrastructure. ThirdPlace is not just a platform—it is a shared effort to build better online spaces together.

# Design

# **ThirdPlace Design Document**

## **1. Introduction**

ThirdPlace is an open-source, decentralized social hangout platform designed to foster conversation and community. The system leverages peer-to-peer (P2P) communication, ensuring user autonomy while allowing volunteers to contribute resources to strengthen the network. The goal is to provide a self-sustaining, privacy-focused alternative to centralized social platforms.

---

## **2. Use Cases**

### **2.1 End User**

**Summary:** A casual participant who interacts with ThirdPlace via a web browser.

#### **Requirements:**

- Access ThirdPlace via a web browser with no installation.
- Engage in conversations in real-time with peers.
- Send and receive messages without relying on a centralized server.
- Share and retrieve content (such as posts, images) from IPFS.
- Have a seamless onboarding experience (peer discovery should be automatic).
- Ensure minimal latency for real-time chat.
- Persist content as long as peers remain online.

### **2.2 Volunteer (Bootstrap Peer/Host Node Operator)**

**Summary:** A user who voluntarily runs a node to improve network stability.

#### **Requirements:**

- Provide a stable, publicly accessible bootstrap node for peer discovery.
- Relay connections for users who struggle with NAT traversal (optional).
- Pin popular user content to IPFS to ensure long-term availability.
- Maintain network health without storing user-sensitive data.
- Operate with minimal setup and automatic updates.
- Log and expose basic network metrics (e.g., number of active peers, uptime).

---

## **3. System Specification**

### **3.1 Communication Model**

- **WebRTC (via LibP2P)**: The primary means of real-time P2P communication between users.
- **LibP2P Pub-Sub**: Handles message propagation in distributed chat rooms.
- **Bootstrap Peers**: Volunteer-run nodes provide an initial peer list for new clients to join the network.
- **Fallback STUN/TURN Servers**: Used for users behind strict NAT/firewalls.

### **3.2 Data Storage Model**

- **IPFS (In-Browser)**: Users temporarily pin their own messages and content.
- **Pinned Content (Host Nodes)**: Volunteers may pin frequently accessed content for long-term persistence.
- **CRDTs  (Conflict-Free Replicated Data Types) for Synchronization**: Ensures eventual consistency in chat logs.

### **3.3 Bootstrap Peer Specifications**

- Runs a **LibP2P daemon** to allow new clients to discover peers.
- Optionally supports **TCP/QUIC** relays for connectivity assistance.
- Hosts an **IPFS node** to pin selected user content.
- Logs basic **network metrics** for health monitoring.

### **3.4 Security & Privacy Considerations**

- **End-to-End Encryption (E2EE) for Messages**: No plaintext messages should be stored.
- **No Centralized Logging**: Bootstrap nodes do not retain message history.
- **User Identity Protection**: Users connect via pseudonymous peer IDs. The exact identity is unkown to the node, only other users are able to see the identities on their end.

---

## **4. Implementation Roadmap**

### **Phase 1: Core P2P Chat**

✅ Implement WebRTC-based messaging (LibP2P)

✅ Set up basic browser IPFS integration

✅ Develop a simple UI in Elm


### **Phase 2: Bootstrap Network**

⬜ Deploy first volunteer-run bootstrap peers

⬜ Enable relay services for NAT traversal

⬜ Implement content pinning for persistence


### **Phase 3: Stability & Feature Expansion**

⬜ Improve UI/UX for seamless onboarding

⬜ Add reputation-based content pinning

⬜ Explore decentralized moderation tools


---

## **5. Conclusion**

ThirdPlace aims to create a sustainable, user-controlled social platform that prioritizes privacy and decentralization. By leveraging P2P technology, we ensure resilience against censorship while providing a meaningful and engaging experience for users.