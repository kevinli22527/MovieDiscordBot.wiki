# Task 1: Create the Database Structure

For this task, we were required to learn the basics of MongoDB. 

To make it easier to use, Kevin structured the database to have _**3 Collections**_:
1. Users - this houses all the information about each bot user (discord id, discord name, display name, watchlist, and turns yielded)
2. Logistics - this houses the list of discord ids, whose turn it is, and the number of users
3. Watched Movies - this houses the collective list of watched movies and the ratings from users

The code for implementing the structure of each collection was written in the infrastructure. It initializes with 2 users currently (Megan and Kevin), but includes a function to allow for future users to be added to the collections.



