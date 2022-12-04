# Task 8: Users must be able to rate the movies that they have watched in a fun and totally non-offensive manner

The rating system is as follows. When it is a user's turn to watch a movie, they watch the movie with the group. After they finish, the user enters the *watched command. This moves the movie to the collective watched list. Once the movie is in the collective watched list, anyone can use the *rate <movie name> <numerical rating> command to rate the movie. This command will not work if the movie is not in the watched list. If a user already has a preexisting rating for the movie, then the old rating is overwritten by the new movie.

`# this method rates a movie for a user, assume inputs are valid`
`# rating should be a string or float`
`def addUserRating(discord_id, movie_name, rating):`

    `rating = float(rating)`

    `client = getMongoClient()`
    `db = client["MovieBot"]`
    `watched_movies = db["WatchedMovies"]`

    `# get the document for the watched movies as a Python dictionary`
    `watched_movies_document = watched_movies.find_one({})`
    `watched_list = watched_movies_document["watched_list"]`
    `for movie_info in watched_list:`
        `if movie_info["nameOfMovie"] == movie_name:`
            `for rating_info in movie_info["userRatings"]:`
                `if rating_info["discord_id"] == discord_id:`
                    `rating_info["rating"] = rating`
                    `watched_movies.replace_one({}, watched_movies_document)`
                    `return`
            `movie_info["userRatings"].append({"discord_id": discord_id, "rating": rating})  # has not returned - append a new rating since user has not rated before`
            `break`

    `# this new document will replace the old document`
    `watched_movies.replace_one({}, watched_movies_document)`
    `return`