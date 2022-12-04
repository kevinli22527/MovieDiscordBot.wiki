# Task 2: Add to User Watch List

For this task, it was necessary to create _**2 functions**_: one to link the backend to database and one to link the frontend to backend. 

The infrastucture code: 
``# adds the movie name to a user's watch list; user identified by the user id``
``def addToWatchList(discord_id, movie_name): ``
    ``client = getMongoClient()``
    ``db = client["MovieBot"]``
 ``# adds the movie name to a user's watch list; user identified by the user id``
``def addToWatchList(discord_id, movie_name): ``
    ``client = getMongoClient()``
    ``db = client["MovieBot"]``
    ``users = db["Users"]``

    ``# get the document for the user as a Python dictionary``
    ``user_document = users.find_one({"discord_id": discord_id})``
    ``user_document["watch_list"].append(movie_name)``

    `# this new document will replace the old document`
    `users.replace_one({"discord_id": discord_id}, user_document)`
    `return   users = db["Users"]`

    `# get the document for the user as a Python dictionary`
    `user_document = users.find_one({"discord_id": discord_id})`
    `user_document["watch_list"].append(movie_name)`

    `# this new document will replace the old document`
    `users.replace_one({"discord_id": discord_id}, user_document)`
    `return`