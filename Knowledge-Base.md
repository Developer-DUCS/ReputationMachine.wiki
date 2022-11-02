A collection of our research into reputation systems and blockchain technologies.

## Table of Contents
1. [Glossary](#glossary)
2. [Overview of Reputation Systems](#overview-of-reputation-systems)

## Glossary
### General Terms
* Reputable Entity (RE)- The software to control, moderate, and administer interactions in-between 3rd party reputation applications and the reputation service.
* 3rd Party Application Subsystem- One of the major responsibilities of the RE, the 3rd part application subsystem is responsible for handling API requests and authentication from applications making service requests to the RE.
* Reputation Network Subsystem- One of the major components of the RE, the Reputation network subsystem is responsible for the publishing and retrieval of reputation receipts to the distributed network of RE.
* Blockchain Subsystem- The blockchain subsystem is one of the major components of the RE responsible for interacting with a blockchain and publishing/ retrieving receipt hashes from the underlying blockchain data structure.
* User Subsystem- The User subsystem is one of the major components of RE responsible for storage and security of cryptographic keys and the storage and administration of receipts. 
* 3rd Party Application Layer- This layer of the system is responsible for interacting with 3rd party applications via an API and abstracting the functions of the network appropriately for ease of use by developers.
* Reputation Abstraction Layer- This layer of the system is responsible for the control, verification, and distribution receipts and the trust-security of the reputation service being provided.
* Blockchain Abstraction Layer- This layer of the system is responsible for the abstraction of the underlying blockchain into usable and blockchain independent services that can be provided to the Reputation Abstraction Layer. 
* Reputation- Information used to make a value judgement about an object or person.
* Karma- The reputation(s) for a user.
* Reputation System- A reputation system is a set of one or more interacting reputation
models. Created in order to build trust through reputation.
* Reputation framework- The execution environment for the reputation system.
* Value Judgements- a value judgement is a takeaway from a reputation statement or a
collection of reputation statements.
* (Reputable) Entities- People or things capable of accruing reputation. Can be either a source or a target of reputational claims. Must always have a unique identifier and is often a database key from an external database.
* Reputation Statements (Claims)- A source implicitly or explicitly makes a claim about a
target.

    * Implicit- Actions taken in relation to an entity.
    * Explicit- Asserted claims regarding an entity.
    * Source- The entity that has made a reputation claim(statement). Sources can comprise
of a variety of sources (users, other reputation models, logs, filters, page scrapers, third-party feeds, recommendation engines, and other reputation roll-ups).
        * User (Source)- A user represents a single person’s interaction with a reputation
system. Formal entities, have reputations for which they are the source of or in which they are the target.
        * Aggregate Source- Reputation systems are about collecting and aggregating multiple reputation statements. The reputation statements that hold these collected claims are known as roll-ups and use the special identifier of the aggregate source.

            ![image](https://user-images.githubusercontent.com/60157369/190937434-1fff78fd-8d1f-48f3-9ccf-8e173695d133.png)

    * Target- Any entity that is the target of reputation claims. Can be any reputable
entity such as users, products, locations, companies, even IP addresses. Even other reputation statements can be reputable entities if reputation claims are made about them.
            * User (Target)- when a user is the reputable entity of a claim, it is known as karma.
    * Claim- The value that the source assigned to the target in the reputation
statement.
        * (Claim) Type- Is the claim a quantitative or qualitative claim and how should it
be interpreted and the process used to interpret and present this data.
        * Quantitative (Claim)- Numeric or quantitative scores are what most
people think of as reputation. Ex. Letter grades, stars, percentages.
        * Qualitative (Claim)- Any reputation information that can’t be readily
parsed by software. Ex. Text reviews, videos, photos.	
Raw score- the score is stored in raw form—as the source created it. Keeping the original value over the normalized value to maintain precision of score.
        * Normalized score- Quantitative scores should be converted to a normalized score to make them easier to compare to each other. Makes it easier to determine the support of your reputation.
* Reputation Model- A reputation model describes all of the reputation statement, events, and processes for a particular context. Usually, a model focuses on a single type of reputable entity.
* Reputation Context- Relevant category for a specific reputation. Someone might be a good mechanic but give terrible stock trading advice.
* Reputation message- information supplied to a reputation process for some sort of computation action. Ex. averaging of stars.
* Reputation process- Using the reputation message, these processes normalize, transform, store, and decide how to route new messages, or, most often, calculate a value.
* Stored Reputation Value- simply, the value that is stored and increased/decreased when a successful reputation statement is made.
* Roll-up- any aggregated reputation score that incorporates multiple inputs over time or from multiple processes. Ex. simple average and simple accumulator.
* Local Reputation- Reputation generated solely through local interactions. Ex. someone
who is known to not take care of personal hygiene, a good neighborhood food joint that gives discounts to regular customers.
* Global Reputation- When strangers who do not have access to local reputation contexts
and need to make decisions regarding a reputable entity. Reputation aggregated in broader contexts. Ex. credit score.
* Positive Reputations- Represent the relative value of an entity or user (relevance,
popularity, even quality).
* Negative Reputations- Identify undesirable content and users for further action.
* Cost Reduction- Used primarily to police entities with negative reputations, is an
automated process usually to preserve the value of a reputation system.
* Virtuous Circle-

![image](https://user-images.githubusercontent.com/60157369/190938778-ef29f1e0-cd72-47e5-a689-2577a84d1f7a.png)

### An Economic Approach
* Sharing Economy- An economic system in which assets or services are shared between private individuals (peer-to-peer). Typically involves some type of online platform that connects buyers and sellers.
* Reputation Banks- Stylistically, the concept of building reputation through one system and carrying it to another system. Allows for maintenance of reputation capital across a variety of services.
* Reputation Capital- The quantitative measure of some entity’s reputational value in some context, such as a community or a marketplace.

### Reputation Systems: Modern Challenges
* Scale- how to manage—and present—an overwhelming inflow of user contributions.
* Quality- How to distinguish good from bad.
* Engagement- How to reward contributors in a way that keeps them coming back.
* Moderation- How to stamp out the worst stuff quickly and efficiently

## Overview of Reputation Systems
### Background
In the pre-internet era, reputations were built over time by interacting with members of a community. Over multiple interactions someone would be able to  determine what a person was like, the degree to which you could trust them, and other important attributes about that person. As you continued to interact, both parties would form opinions of the other and these opinions would dictate future interactions.

When online, we interact with many entities. These entities may be other users, the content they produce, online retailers, etc. We may only interact with these entities once. You may only buy one product from a seller, respond to one post from a user, or view a webpage once. Given the nature of how we interact online, we do not have the interaction history we have with people in real life. So, on our own, we do not have the information we need to determine if someone online is reputable or if we should trust them. To combat this issue, many sites employ a reputation system. A reputation system is a system that is used to collect, distribute, and aggregate feedback. 

### Reputation System Basics
#### A good reputation system requires three basic properties. 
1. Entities are long lived - For a reputation system to succeed, the entities involved need to have a long lifespan. Without a long lifespan, there is not ample time for a suitable reputation to be built for the entity. 
2. Feedback about current actions are captured and distributed in the future - This is the core of the reputation machine. Data has to be collected about what entities are doing right now. This data is distributed to other entities later. 
3. Feedback guides future decisions - When feedback is distributed, that information has to be used to guide current interactions. If the feedback is not used to guide future interactions, the data is not being used for it's intended purpose. The essence of this is seen in the virtuous cycle, which is shown in the glossary above. 

#### Three steps in a reputation system
1. Eliciting Feedback - For a system to succeed, you have to collect feedback. Users have to be incentivized to give feedback, and must give accurate and reliable feedback. Feedback may take many forms. It can be a quantitative score, such as any numeric score that is assigned to a property or it may be qualitative, such as a text review.  
2. Distributing Feedback - After getting feedback, you have to distribute this feedback for others to see. When distributing reputation information, it is important to make sure an entity's reputation stays tied to that entity. A major flaw of many reputation systems is that an entity may be able to create a new account and erase all previous reputation data. It is also important to note that reputation data is not, and should not, be portable between sites and other reputation scopes. Reputation information is only valid in the environment that it was collected.
3. Aggregating Feedback - When displaying feedback information, it is important to display aggregated data. This includes averages, summations, or any other form of combining data into one score that can be ingested by another entity quickly. For most applications, a list of raw reputation data will not work well. Many users will not be able to use that information effectively. It will also take a lot of work to look through the data making the information less accessible. However, these aggregated scores will lose some information contained in the raw data. It is important to consider what information is lost and how this may affect the data you are displaying. 

#### What is a reputation statement?
A reputation statement is anything that claims a fact or opinion about another entity's reputation. The three main components of a reputation statement are the source, the claim, and the target. The source is what is making the reputation claim. The source may be another entity asserting something about the reputation of another or it may be an automated system that is tracking information and making a reputation statement based on that information. The claim is what is being said about an entity's reputation. The claim is what will have an impact on an entities reputation. This claim will be distributed as outlined in the previous section. The target is the entity that the claim is about. When designing a reputation system it is important to remember that all reputation statements should be in the form "A source makes a claim about a target."

#### Two Types of Reputation
1. Positive Reputation -  Positive reputation identifies the relative value of an entity. Positive reputation is used to track the relevance, popularity, or quality of an entity, and is used to promote or feature the best content. 
2. Negative Reputation - Negative reputation is used to track the bad behavior of entities. Bad behavior may include things such as terms of service (TOS) violations or creating offensive or inappropriate content. Negative reputation is used to identify and remediate the issues related to the source of the negative reputation.

#### Common Reputation Systems
Below is a list of some of the most common reputation systems. These systems may be combined to create more complex and robust systems. In the following explanations, many references to social media and user generated content are used to illustrate how the system works. However, many of these systems will have applications outside of the scope of social media and user generated content. 
* Favorite and flags - The favorites and flags reputation system is used to identify exceptionally good or exceptionally bad content. A few common favorites and flags systems are listed below.
    * Vote to promote - Vote to promote is a system that has entities vote to identify what content is good and bad. One example of this system is something like that used on Facebook or Instagram, where only a positive reaction is available. Another example is a System like YouTube or Reddit, where entities are able to give either a positive or negative vote. 
    * Favorites - To measure what content users like, many sites have ability to save or favorite content. The site can track what content is being saved most and can use that information to promote the content that users like most. For example, a cooking site may let you save a recipe to view later. The website would be able to see which recipes are being saved more frequently and could use that information to promote more popular recipes.
    * Report Abuse - Reporting abuse is a negative reputation system that is used to mark content as inappropriate or against a site's terms of service. In this system, users are able to flag inappropriate content to be reviewed. This content may be reviewed by a human moderator or automatically removed. Users who repeatedly have their content flagged as inappropriate may have there account reprimanded in some way. This system is implemented on many social media platforms including Instagram and Snapchat where you are able to report inappropriate users or content.
* This or That Voting - In this or that voting, users are asked to select the most fitting description from a set list of options. BuzzFeed is a notable platform that uses this or that voting. At the bottom of an article, users are asked to choose "LOL", "WIN", "CUTE", "WTF", "FAIL", "OMG", "❤️", or "💔". This can give other users an idea of what to expect from an article.
* Ratings - Ratings are quantitative information about the quality of an entity. This may take the form of giving an entity a certain number of stars, a percentage, or any other way of collecting quantitative information. Many ecommerce sites, such as Amazon, collect ratings by having users rate a product by assigning a certain number of stars to that product. 
* Reviews - Reviews are blocks of text where users are invited to share their opinion about another entity. Reviews offer a place for users to say whatever they may like and are used to gain specific, qualitative data about an entity's reputation. Reviews are often used alongside ratings. Again, they are often used on ecommerce sites, such as Amazon, where buyers are invited to tell other users about their experience with a seller. 
* Points - Points are used to track entity interactions across a site. For instance, a site may keep track of the actions users take on their site. To do this, they assign a certain number of points to each action that impacts reputation. This is tracked and is added to a score associated with a user's account. This score may or may not be visible to other users. If it is visible, other users can see how reputable your account is. If it is not visible, a site may use this information to promote users with more points. 
* Karma - Karma is used as way to track the overall reputation of an entity. Karma is very similar to the points method mentioned above. There are several forms of karma that are discussed in more detail below.
    * Participation Karma - Participation karma is identical to the points system described above with one notable difference: some actions may have a negative score. These points are accumulated over time and users may gain or lose points based on the actions they take.
    * Quality Karma - Quality karma is used to track the quality of content a user produces. Other users are able to give points for content that they think is good or may be able to subtract karma for content they think is subpar. Reddit is a good example of quality karma. Users on Reddit are able to upvote or downvote other user's posts and this is reflected in the user's karma going up or down. (Note: Reddit's karma system does not have a one-to-one correlation between the number of upvotes and downvotes and how much karma the user gains or loses. However, upvotes result in an increase in user karma and downvotes result in a decrease of user karma.)
    * Robust Karma - Robust karma combines both participation karma and quality karma. This means that the users with the highest karma are both active in the community and produce quality content.
* Reputation Decay - This isn't strictly a reputation system but, is a way of dealing with reputation scores. In some systems, you may want to have recent activity impact an entities reputation score more. If this is the case, all sources of reputation must be saved in depth and more recent activity can be weighted more heavily. Older sources of reputation may also be completely dropped from an entities reputation meaning that an entities reputation may decay to zero without having new sources of reputation. 