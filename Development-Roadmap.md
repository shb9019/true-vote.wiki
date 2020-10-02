**Front-end Stack:** React and Redux  
**Back-end Stack:** Flask (Just because there's a lot of nice packages for crypto, open to suggestions)


**Note:** This roadmap might change drastically as stages progress.

## **Ideation Phase - 4th October to 17th October**

#### How to store user data that is completely encrypted?  

Since the people maintaining the server will be involved in the polls as well, we need to target such that user votes and balances are completely encrypted. This brings up multiple problems to solve.

1. **Computing total votes in a poll:** The fact that a user is voting for an option itself should be encrypted. That information should not even be revealed by the server. A zero-knowledge secure multi-party computation should take place. Without knowing what the users voted for, the server will be able to compute the poll result.

2. **Updating balance of user:** The user should be able to vote, hence decrementing the vote credits. But, the number of vote credits decremented should be a secret to the server. The server should only be able to know that the reduction of balance is valid. Zero-knowledge proof should be generated here. Might be computationally heavy.

Only information of user such as email and name should be available to the server unencrypted. This data should also only be accessible by admins of vote groups the user is part of.

The admin of a vote group can generate group join links which will be shared. The admin has to accept the joining of users as well to avoid having the same person joining using multiple accounts.

#### Understanding all required user information

Need to analyze different circumstances such as,

1. Registration
2. Proving one-person one-account (Thinking of using a webmail, but can be flexible)
3. Becoming an admin
4. During Voting
5. During Vote Count
6. During Balance Updates

Optionally, we can complete the db design in this phase.

#### Creating a boilerplate for frontend and backend

## **Development Stage 1 - 18th October to 31st October**

#### Front-end

1. Registration, Login, Admin and Vote page UIs (Need not be fancy)
2. UI Design for next phase.

#### Back-end

1. Database and tables creation
2. Complete user registration and login

#### Miscellaneous

Depends on ideation Stage. This section will constitute things such as methods to create zk proofs
and frameworks for multi-party computation.

## **Development Stage 2 - 1st November to 14th November**
(Expecting DWoC people to start contributing in this stage)

1. Integration of registration, login and admin flow.
2. Final UI revamp.
3. Completion of vanilla vote, vote count and balance logic i.e., without any zero-knowledge involvement

## **Development Stage 3 - 15th November to  28th November**

1. Complete integration of Frontend and Backend
2. Finalize code for zk proofs and circuits.

## **Development Stage 3 - 15th November to  28th November**

1. Tweaks to UI/UX
2. Integration of zk stuff with backend.

## **Development Stage 3 - 29th November to  12th December**

We'll need this.

## **Internal Testing - 13th December to 26th December**

Most bugs and minor feature additions will come in this stage which should help DWoC people.

## **User Acceptance Testing - 27th December to 9th January**

This stage will bring up feature requests and bugs we didn't think of.

## **Final Deployment - 10th January to 16th January**

Publishing for the public and doing publicity and other PR stuff.