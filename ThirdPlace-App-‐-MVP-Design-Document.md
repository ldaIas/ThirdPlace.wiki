# ThirdPlace App - Design Document

## Vision Statement
ThirdPlace helps singles and small groups coordinate intimate, ad-hoc social activities in their local community, creating natural opportunities for meaningful connections and combating social isolation.

## Core Problem
Singles want to engage in social activities but often avoid going alone to venues like bars, coffee shops, events, or outdoor activities. Existing solutions like Meetup focus on large groups and recurring events, while dating apps create artificial, high-pressure interactions.

## Target User Personas

### Primary: "The Social Single" (25-35)
- Single professional who enjoys social activities
- Has interests/hobbies but lacks a consistent social group
- Comfortable meeting new people but doesn't want to go places alone
- Looking for both platonic connections and potential romantic interests
- Values authentic, low-pressure social interactions

### Secondary: "The New-in-Town" (22-40)
- Recently moved to a new city
- Wants to build a social circle and explore local venues
- May be single or in a relationship but partner unavailable
- Seeks activity partners for shared interests

## Core User Stories

### Primary User Stories
1. **As a single person**, I want to propose going to a specific venue/activity so that others can join me and I don't have to go alone.

2. **As someone looking for plans**, I want to see what social activities others are organizing in my area so I can join something interesting.

3. **As a user**, I want to connect with people before meeting up so I can feel safe and comfortable about the meetup.

4. **As a user**, I want the app to facilitate balanced group dynamics so meetups feel natural and inclusive.

### Secondary User Stories
5. **As a user**, I want my posts to be visible long enough to attract participants but disappear after the event to keep content fresh.

6. **As a user**, I want to verify that other users are real people to ensure safety and authenticity.

7. **As a user**, I want to only see activities from people in my local community to ensure meetups are geographically feasible.

## Key Features

### MVP Features

#### Activity Posts
- Users create posts proposing specific activities with venue, time, and group size
- Posts include: activity description, venue/location, proposed time/date, max participants
- Posts automatically expire after the proposed event time
- Geographic filtering ensures only local users see posts

#### Interest & RSVP System
- Users can express interest in posts
- Post creators can accept/decline interest requests
- Gender balancing: Posts can specify "balanced" or "anyone" - balanced posts close to new RSVPs of one gender once target ratio is reached
- Group size tags: Posts tagged with preferred group size ("1-on-1", "2 others", "2-3", "minimum N people")
- In-app messaging between interested parties before meetup
- Group chat creation once meetup is confirmed
- Posts automatically close once target group size is reached

#### User Profiles
- Minimal profiles: first name, age, brief bio, interests/activities
- Photo verification system for authenticity
- Basic verification (phone number, possibly ID verification)

#### Geographic Constraints
- City-wide geographic boundaries
- Users only see posts from their metropolitan area
- Location verification to prevent fake locations

### Future Features
- Reputation/rating system based on meetup attendance
- Activity categories and filtering
- Recurring activity suggestions
- Integration with venue APIs for event information

## User Flow Examples

### Creating an Activity
1. User opens app, taps "Create Activity"
2. Selects activity type (drinks, coffee, hiking, etc.)
3. Specifies venue/location and proposed time
4. Sets group size preference (1-on-1, small group 3-4, etc.)
5. Adds description and posts to local feed

### Joining an Activity
1. User browses local activity feed
2. Finds interesting activity, taps to view details
3. Expresses interest or messages organizer
4. Organizer accepts, creates group chat
5. Final details coordinated in group chat
6. Users meet at specified location

## Technical Considerations

### P2P Architecture
- IPFS for distributed content storage and addressing
- OrbitDB for database implementation and state management
- Activity posts persist across network until expiration via IPFS pinning
- libp2p relay nodes on Akash Network for connection management
- Posts replicated across local peer network with defined lifecycle

### Content Expiration
- Posts remain visible until proposed event time by default
- Authors can set earlier expiration dates if desired
- Posts automatically close/expire when target RSVPs are reached
- Failed meetups (no RSVPs) expire at event time
- Successful meetup history could be preserved for reputation

### Safety & Moderation
- User reporting system for inappropriate behavior
- Community-driven moderation for obvious spam/abuse
- Identity verification to reduce fake profiles
- Block/mute functionality

## Success Metrics
- **Primary**: Number of successful meetups (users who RSVP actually meet)
- **Secondary**: User retention (users who continue creating/joining activities)
- **Engagement**: Posts that receive interest/RSVPs vs. those that don't
- **Community Health**: Reports of positive experiences vs. safety concerns

## Open Questions & Decisions Needed

1. **Identity Verification**: What level of verification balances safety with accessibility?
2. **Group Size**: Should there be different flows for 1-on-1 vs. group activities?
3. **Gender Balance**: Should the app actively try to maintain gender balance in groups? ✓ *Resolved: User-specified preference with automatic RSVP balancing*
4. **Post Persistence**: How long should posts remain visible if they don't get interest? ✓ *Resolved: Until event time, with author-controlled early expiration*
5. **Pricing Model**: How to sustain development with pure donation model?

## Next Steps for MVP
1. Define minimum viable post lifecycle and expiration rules
2. Design basic user verification system
3. Create wireframes for core user flows
4. Determine geographic boundary implementation
5. Plan P2P data persistence strategy for posts