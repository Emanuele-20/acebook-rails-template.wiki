**On Monday of week 2 we were set the following challenge from the 'customer':**

Due to a shift in the product market-fit that we are trying to achieve, we need to implement a new feature. Please prioritise this above all other features, including anything you have started working on.
The new feature to prioritise working on is:

* Friending

DESCRIPTION

* Users want to be able to indicate that they are friends with other users of JjerBook.

ACCEPTANCE CRITERIA

A signed in user can:

* indicate that they are friends with another user
see the list of another user’s marked friends When a user has been marked as a friend by another user, the other user is added to their friends list.

## Approach

### Monday

Due to the priority of the new feature at hand, all work on alternative branches was halted immediately. Both pairing teams gathered together to discuss a plan for implementation of this new feature along with a timescale for its completion. It was decided that this feature should fully functional by close of play Wednesday(6pm). 

### Tuesday

At Tuesdays morning standup all members of the team admitted they were a little stumped on the technical aspects of this task. Was an entire new database required? How many? And with what foreign keys? It was decided that all members would conduct 1hr - 1.5hrs  of solo research to start the day off - with any interesting articles / blogs found quickly shared on our slack channel.

The following detailed blog post was found: 

[Friends & Friendships in Rails](https://medium.com/@elizabethprendergast/using-custom-relation-queries-to-establish-friends-and-friendships-in-rails-and-activerecord-6c6e5825433a)

Following this we dropped onto our Miro board to begin drawing up some diagrams on the logic and relationship between our Friendship Database and the Users database. 

**IMAGE OF FRIENDSHIP TABLE PLUS COLUMNS HERE HIGHLIGHTING FOREIGN KEYS, & diagram of users in middle from MIra**

As can be seen above, a 'Friendship' is a 2 way relationship: a user can have a relationship with a friend & the friend must have a relationship with the user, however **the friend is really just another user.**

After understanding this key point, we realised that our friendship table would require 6 respective columns: friendship_id, user_id , friend_id, confirmed (for later implementation of accepting & declining requests) along with the standard timestamp columns. Of importance was that user_id and friend_id would both be foreign keys from the users table - since for user to be friends with another user **they must both exist as users.**

The team finished Tuesday actively playing around with code found and applying it to our own models. Importantly we found that when writing code and explaining concepts actively to eachother, the concepts were understood far quicker. 

### Wednesday 





 






