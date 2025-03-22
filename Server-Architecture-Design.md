<html><body>
<h1><strong>Scaling ThirdPlace: A Community-Driven Approach</strong></h1>
<h2><strong>The Challenge</strong></h2>
<p>One of the biggest challenges we face in scaling ThirdPlace is the lack of centralized resources. As a free and open-source project (FOSS) with no revenue model, relying on expensive cloud services for hosting is simply not feasible. At the same time, it is impractical for a single individual to host the entire network on personal hardware, no matter how powerful.</p>
<h2><strong>Our Approach: A Community-Powered Network</strong></h2>
<p>ThirdPlace is built on the idea that communities should shape their own spaces, both in the real world and online. Rather than relying on centralized servers controlled by a single entity, we empower community members to host their own ThirdPlace instances. This decentralized approach mirrors how real-world third places—like cafes, parks, and community centers—are maintained by the people who use them.</p>
<p>To support this vision, we provide a release package that allows anyone to set up a ThirdPlace server on their own machine. Each independently hosted instance is responsible for a set of community spaces—geo-locked chat rooms where people can connect and interact. Every instance also maintains its own database, ensuring data is locally controlled rather than stored in a monolithic system.</p>
<p>Because each service is independently operated, users who wish to move between ThirdPlace instances must explicitly migrate their accounts. This ensures that communities retain autonomy while giving users the flexibility to find and participate in the spaces that best fit their needs.</p>
<p>By distributing the responsibility of hosting, we create a resilient, community-driven network that thrives without dependence on centralized infrastructure. ThirdPlace is not just a platform—it is a shared effort to build better online spaces together.</p>
<hr>
<h1><strong>Design</strong></h1>
<h2><strong>1. Introduction</strong></h2>
<p>ThirdPlace is an open-source, decentralized social hangout platform designed to foster conversation and community. The system leverages peer-to-peer (P2P) communication, ensuring user autonomy while allowing volunteers to contribute resources to strengthen the network. The goal is to provide a self-sustaining, privacy-focused alternative to centralized social platforms.</p>
<hr>
<h2><strong>2. Use Cases</strong></h2>
<h3><strong>2.1.1 End User</strong></h3>
<p><strong>Summary:</strong> A casual participant who interacts with ThirdPlace via a web browser.</p>
<h4><strong>Requirements:</strong></h4>
<ul>
<li>Access ThirdPlace via a web browser with no installation.</li>
<li>Engage in conversations in real-time with peers.</li>
<li>Send and receive messages without relying on a centralized server.</li>
<li>Share and retrieve content (such as posts, images) from IPFS.</li>
<li>Have a seamless onboarding experience (peer discovery should be automatic).</li>
<li>Ensure minimal latency for real-time chat.</li>
<li>Persist content as long as peers remain online.</li>
</ul>
<h3><strong>2.1.2 User Creates an Account</strong></h3>
<ul>
<li>When a new user joins, the client <strong>generates a cryptographic keypair</strong> (<code>ed25519</code> or <code>secp256k1</code>).</li>
<li>The <strong>public key</strong> is used as the <strong>Decentralized Identifier (DID)</strong> (e.g., <code>did:peer:Qm123...</code>).</li>
<li>The <strong>private key</strong> remains stored locally (browser storage, IndexedDB, or manually exported).</li>
<li>The user can optionally <strong>publish profile metadata</strong> (username, avatar) to IPFS for discoverability.</li>
</ul>
<h3><strong>2.1.3 Returning User Login</strong></h3>
<ul>
<li>The client loads the stored <strong>private key</strong>.</li>
<li>A <strong>challenge is generated</strong>, and the user signs it using their private key.</li>
<li>Other peers verify the <strong>signature</strong> to authenticate the user.</li>
<li>If the private key is lost, recovery requires a <strong>backup export</strong> or a <strong>social recovery mechanism</strong>.</li>
</ul>
<h3><strong>2.2 Volunteer (Bootstrap Peer/Host Node Operator)</strong></h3>
<p><strong>Summary:</strong> A user who voluntarily runs a node to improve network stability.</p>
<h4><strong>Requirements:</strong></h4>
<ul>
<li>Provide a stable, publicly accessible bootstrap node for peer discovery.</li>
<li>Relay connections for users who struggle with NAT traversal (optional).</li>
<li>Pin popular user content to IPFS to ensure long-term availability.</li>
<li>Maintain network health without storing user-sensitive data.</li>
<li>Operate with minimal setup and automatic updates.</li>
<li>Log and expose basic network metrics (e.g., number of active peers, uptime).</li>
</ul>
<hr>
<h2><strong>3. System Specification</strong></h2>
<h3><strong>3.1 Communication Model</strong></h3>
<ul>
<li><strong>WebRTC (via LibP2P):</strong> The primary means of real-time P2P communication between users.</li>
<li><strong>LibP2P Pub-Sub:</strong> Handles message propagation in distributed chat rooms.</li>
<li><strong>Bootstrap Peers:</strong> Volunteer-run nodes provide an initial peer list for new clients to join the network.</li>
<li><strong>Fallback STUN/TURN Servers:</strong> Used for users behind strict NAT/firewalls.</li>
</ul>
<h3><strong>3.2 Data Storage Model</strong></h3>
<ul>
<li><strong>IPFS (In-Browser):</strong> Users temporarily pin their own messages and content.</li>
<li><strong>Pinned Content (Host Nodes):</strong> Volunteers may pin frequently accessed content for long-term persistence.</li>
<li><strong>CRDTs&nbsp;(Conflict-Free Replicated Data Types) for Synchronization:</strong> Ensures eventual consistency in chat logs.</li>
</ul>
<h3><strong>3.3 Bootstrap Peer Specifications</strong></h3>
<ul>
<li>Runs a <strong>LibP2P daemon</strong> to allow new clients to discover peers.</li>
<li>Optionally supports <strong>TCP/QUIC</strong> relays for connectivity assistance.</li>
<li>Hosts an <strong>IPFS node</strong> to pin selected user content.</li>
<li>Logs basic <strong>network metrics</strong> for health monitoring.</li>
</ul>
<h3><strong>3.4 Security &amp; Privacy Considerations</strong></h3>
<ul>
<li><strong>End-to-End Encryption (E2EE) for Messages:</strong> No plaintext messages should be stored.</li>
<li><strong>No Centralized Logging:</strong> Bootstrap nodes do not retain message history.</li>
<li><strong>User Identity Protection:</strong> Users connect via pseudonymous peer IDs. The exact identity is unknown to the node, only other users are able to see the identities on their end.</li>
</ul>
<h3><strong>3.4.1 Authentication Comparison</strong></h3>

Feature | Traditional Login (Username/Password) | ThirdPlace (DID + Private Key)
-- | -- | --
Authentication | Server verifies credentials | User signs a challenge locally
Storage | Stored in a central database | Stored client-side (local storage or manually exported)
Recovery | Password reset via email | Needs backup key or social recovery
Trust Model | Relies on a trusted server | Fully decentralized & self-sovereign


<hr>
<h2><strong>4. Implementation Roadmap</strong></h2>
<h3><strong>Phase 1: Core P2P Chat</strong></h3>
<p>✅ Implement user did and private key issuance<br>
✅ Implement WebRTC-based messaging (LibP2P)<br>
✅ Set up basic browser IPFS integration<br>
✅ Develop a simple UI in Elm</p>
<h3><strong>Phase 2: Bootstrap Network</strong></h3>
<p>⬜ Deploy first volunteer-run bootstrap peers<br>
⬜ Enable relay services for NAT traversal<br>
⬜ Implement content pinning for persistence</p>
<h3><strong>Phase 3: Stability &amp; Feature Expansion</strong></h3>
<p>⬜ Improve UI/UX for seamless onboarding<br>
⬜ Add reputation-based content pinning<br>
⬜ Explore decentralized moderation tools</p>
<hr>
<h2><strong>5. Conclusion</strong></h2>
<p>ThirdPlace aims to create a sustainable, user-controlled social platform that prioritizes privacy and decentralization. By leveraging P2P technology, we ensure resilience against censorship while providing a meaningful and engaging experience for users.</p>
</body></html>
</body>
</html>