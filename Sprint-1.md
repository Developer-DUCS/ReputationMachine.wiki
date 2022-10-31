## Reputation Systems - Initial Value
- Generating trust through the accumulation of reputation
- Multiple reputation models
- Reputable entities - Objects that have reputation value
- Reputation statements - Add or detract reputation value

## Defining Terms
- Glossary of terms - available in the knowledge base
- Necessary to distinguish common vocabulary
- Mutable, can grow as scope of project demands
- Primarily used for reference

## Reputation Systems
- What is a reputation system?
    - A system that collects, distributes, and aggregates feedback about participants’ past behavior
- Three properties of reputation systems
    - Entities are long lived - track reputation history
    - Current feedback is captured and distributed in the future
    - Feedback guides future decisions - people have to pay attention to reputation
- Three steps in a reputation system
    - Eliciting feedback
    - Distributing feedback
    - Aggregating feedback

## Issues with reputation systems
- Scalability - How do you grow a system?
- Quality- How to make sure users give high quality feedback?
- Engagement - How do you make sure users engage with the system?
- Moderation - How do you maintain a reputation system>

## Basic Reputation Systems
- Favorites and flags
    - Upvote/Downvote
    - Favorites
    - Report Abuse
- This or that - Select feedback from a limited list
- Ratings
- Reviews
- Points - Gain points by interacting
- Karma
    - Gain karma by interacting
    - Gain karma for quality posts/comments/etc

## Combining Systems
- Most great reputation systems combine several simpler systems
- Ebay's reputation system as an example:

![ebay](https://user-images.githubusercontent.com/60157369/198913748-17513cf2-a883-4062-9f47-0c3dfa75d50c.png)

## Python, Bit, Web3
![code1](https://user-images.githubusercontent.com/60157369/198914796-5729c54d-56fb-44bc-bba0-ea4c8befe029.png)
![code2](https://user-images.githubusercontent.com/60157369/198914807-961bb8f1-eddc-43b6-bb8b-53a596a3ba5f.png)
![code3](https://user-images.githubusercontent.com/60157369/198914814-843c0820-4d91-4d6a-9f4f-a1fe77e99054.png)

## Embedded Data
![blockcypher](https://user-images.githubusercontent.com/60157369/198914891-cac9dc48-a412-4797-b2f0-7ef8c995deca.png)
![blockData](https://user-images.githubusercontent.com/60157369/198914896-cba8cf22-7f59-47f5-8422-82f8be06d421.png)

## Technical and Architectural Decision

BTC
- Pros
    - Simple (comparatively)
    - Stable
    - Better understood
- Cons 
    - Slow(er)
    - Reading block info is an open problem

ETH
- Pros
    - Fast
    - Already required to use API that can provide more functionality. (May not be trustless)
- Cons
    - Less stable (consensus changes and lower confirmation times create more frequent fork events)
    - More complex (how does gas work again?)
    - Less understood (in comparison)

Python
- Well supported, team is already comfortable - Our programming language of choice

Physical Abstraction
- Present higher levels of software with common interface/tools regardless of underlying chain details