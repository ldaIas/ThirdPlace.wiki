# ThirdPlace Development Roadmap

## Phase 1: Foundation & Core Infrastructure

### [Epic 1.1](https://github.com/ldaIas/ThirdPlace/issues/40): IPFS Network Foundation
**Goal**: Establish IPFS-based data storage and networking
**Deliverable**: Working IPFS node with content storage/retrieval

**Tasks:**
- [ ] Set up IPFS node configuration for clients
- [ ] Implement basic content storage and retrieval
- [ ] Test IPFS peer discovery and networking
- [ ] Set up content pinning strategy for persistence
- [ ] Add IPFS node health monitoring
- [ ] Configure IPFS for optimal performance

**Sub-design needed**: IPFS node configuration, content pinning strategy

### Epic 1.2: OrbitDB Data Management
**Goal**: Implement stateful data management for posts and messages
**Deliverable**: Activity posts and user data managed via OrbitDB

**Tasks:**
- [ ] Set up OrbitDB integration with IPFS
- [ ] Design activity post data schema and OrbitDB structure
- [ ] Implement post creation, updates, and state tracking
- [ ] Set up user profile and inbox OrbitDB databases
- [ ] Add data synchronization between peers
- [ ] Implement post lifecycle management (created → active → expired)

**Sub-design needed**: OrbitDB database schemas, data synchronization strategy

### Epic 1.3: Pinning Service Backend
**Goal**: Ensure content persistence via decentralized pinning service
**Deliverable**: Akash-hosted pinning service that keeps posts available

**Tasks:**
- [ ] Adapt existing relay node code for pinning service functionality
- [ ] Integrate pinning service API (Pinata/Web3.Storage)
- [ ] Implement secure environment variable handling for API keys
- [ ] Create client-to-backend communication for pinning requests
- [ ] Add post expiration logic (automatic unpinning after event dates)
- [ ] Deploy and test pinning service on Akash Network
- [ ] Document setup for community deployment

**Sub-design needed**: Backend API specification, secret management strategy, deployment configuration

### Epic 1.4: Geographic System
**Goal**: Implement location-based post filtering
**Deliverable**: Users only see posts from their geographic area

**Tasks:**
- [ ] Design geographic boundary system (city-level)
- [ ] Implement user location verification (IP + optional manual)
- [ ] Create geographic filtering for OrbitDB post queries
- [ ] Add location privacy controls
- [ ] Test boundary edge cases and accuracy

**Sub-design needed**: Geographic boundary definitions, privacy considerations

## Phase 2: Core User Features

### Epic 2.1: User Identity & Authentication
**Goal**: Basic user profiles and verification
**Deliverable**: Users can create profiles and verify identity

**Tasks:**
- [ ] Design minimal user profile schema
- [ ] Implement phone number verification
- [ ] Add basic profile creation (name, age, bio, interests)
- [ ] Create photo verification system
- [ ] Implement user keypair generation and management
- [ ] Add profile editing and privacy controls

**Sub-design needed**: Identity verification flow, profile data structure, key management

### Epic 2.2: Activity Post System
**Goal**: Users can create and discover activities
**Deliverable**: Working activity creation and browsing

**Tasks:**
- [ ] Implement post categorization system (drinks, coffee, hiking, etc.)
- [ ] Add group size preference tags ("1-on-1", "2-3", etc.)
- [ ] Create gender balance preference setting
- [ ] Implement post expiration logic in OrbitDB
- [ ] Add client-side pinning requests to backend service
- [ ] Add post browsing and filtering interface
- [ ] Create post detail view

**Sub-design needed**: Activity categories, post creation UX flow, filtering system, pinning integration

### Epic 2.3: RSVP & Interest System
**Goal**: Users can express interest and organize groups
**Deliverable**: Working interest/RSVP flow with group formation

**Tasks:**
- [ ] Implement interest expression on posts via OrbitDB updates
- [ ] Create RSVP acceptance/decline for post authors
- [ ] Add gender balancing logic for RSVPs
- [ ] Implement automatic post closure when target group size reached
- [ ] Create group formation notification system
- [ ] Add RSVP status tracking and updates
- [ ] Integrate RSVP changes with pinning service (unpin when expired)

**Sub-design needed**: RSVP state machine, gender balancing algorithm, group formation UX

## Phase 3: Communication & Safety

### Epic 3.1: IPFS-Based Messaging
**Goal**: Users can communicate via distributed messaging
**Deliverable**: Direct messaging and group chat via OrbitDB

**Tasks:**
- [ ] Design OrbitDB inbox structure for each user
- [ ] Implement encrypted message storage on IPFS
- [ ] Create message thread management system
- [ ] Add message synchronization between users
- [ ] Implement group chat via shared OrbitDB
- [ ] Add message status tracking (sent, delivered, read)

**Sub-design needed**: Message encryption scheme, OrbitDB inbox architecture

### Epic 3.2: Safety & Moderation
**Goal**: Basic safety features and content moderation
**Deliverable**: Users can report issues and block others

**Tasks:**
- [ ] Implement user blocking and muting
- [ ] Create report system for inappropriate content/behavior
- [ ] Add community-driven content flagging
- [ ] Implement basic spam detection
- [ ] Create safety guidelines and user education
- [ ] Add emergency contact sharing for meetups

**Sub-design needed**: Reporting workflow, moderation queues, safety features UX

## Phase 4: Polish & Launch Preparation

### Epic 4.1: Mobile App Development
**Goal**: Native mobile application
**Deliverable**: iOS/Android apps ready for app stores

**Tasks:**
- [ ] Choose mobile development framework (React Native, Flutter, native)
- [ ] Port core functionality to mobile
- [ ] Implement push notifications for RSVPs/messages
- [ ] Add mobile-specific UX optimizations
- [ ] Integrate device location services
- [ ] Prepare app store listings and assets

**Sub-design needed**: Mobile UX adaptation, notification strategy

### Epic 4.2: Beta Testing & Feedback
**Goal**: Test with real users and iterate
**Deliverable**: Refined app based on user feedback

**Tasks:**
- [ ] Recruit beta testing group (target 50-100 users)
- [ ] Implement feedback collection system
- [ ] Create onboarding flow and tutorials
- [ ] Add analytics for user behavior tracking
- [ ] Iterate on UX based on feedback
- [ ] Stress test P2P network with multiple users

**Sub-design needed**: Beta testing strategy, onboarding flow, analytics implementation

### Epic 4.3: Launch Infrastructure
**Goal**: Prepare for public launch
**Deliverable**: Scalable infrastructure and launch plan

**Tasks:**
- [ ] Optimize IPFS network performance and reliability
- [ ] Set up IPFS pinning services for content persistence
- [ ] Implement monitoring for IPFS network health
- [ ] Create backup strategies for critical OrbitDB data
- [ ] Prepare marketing website and materials
- [ ] Set up donation/funding infrastructure
- [ ] Create user support system

**Sub-design needed**: IPFS scaling strategy, marketing approach, support workflows

## Phase 5: Growth & Enhancement (Post-MVP)

### Epic 5.1: Advanced Features
- Reputation/rating system
- Activity recommendations
- Integration with venue APIs
- Recurring activity suggestions
- Advanced matching algorithms

### Epic 5.2: Community Features
- Interest-based communities within geographic areas
- Event discovery and integration
- Local business partnerships
- Community-driven meetup suggestions

## Immediate Next Steps (Week 1-2)
1. **Epic 1.1 Planning**: Set up IPFS node and test basic content operations
2. **Epic 1.2 Planning**: Design OrbitDB schemas for posts and user data
3. **Epic 1.3 Planning**: Adapt relay node code for pinning service functionality
4. **Development Environment**: Set up development tools and repositories
5. **Technology Validation**: Build simple IPFS + OrbitDB + pinning proof of concept

## Success Criteria for MVP Launch
- [ ] 10+ successful meetups organized through the app
- [ ] 100+ registered users in initial geographic area
- [ ] <5% reported safety/moderation issues
- [ ] 80%+ uptime for P2P infrastructure
- [ ] Positive user feedback on core user experience