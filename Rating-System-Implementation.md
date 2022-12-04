# Task 9: Users must be able to rate the movies that they have watched in a fun and totally non-offensive manner

The rating system is as follows. When it is a user's turn to watch a movie, they watch the movie with the group. After they finish, the user enters the *watched command. This moves the movie to the collective watched list. Once the movie is in the collective watched list, anyone can use the *rate <movie name> <numerical rating> command to rate the movie. This command will not work if the movie is not in the watched list. If a user already has a preexisting rating for the movie, then the old rating is overwritten by the new movie.

### The Infrastructure Code:

```
# this method rates a movie for a user, assume inputs are valid
# rating should be a string or float
def addUserRating(discord_id, movie_name, rating):

    rating = float(rating)

    client = getMongoClient()
    db = client["MovieBot"]
    watched_movies = db["WatchedMovies"]

    # get the document for the watched movies as a Python dictionary
    watched_movies_document = watched_movies.find_one({})
    watched_list = watched_movies_document["watched_list"]
    for movie_info in watched_list:
        if movie_info["nameOfMovie"] == movie_name:
            for rating_info in movie_info["userRatings"]:
                if rating_info["discord_id"] == discord_id:
                    rating_info["rating"] = rating
                    watched_movies.replace_one({}, watched_movies_document)
                    return
            movie_info["userRatings"].append({"discord_id": discord_id, "rating": rating})  # has not returned - append a new rating since user has not rated before
            break

    # this new document will replace the old document
    watched_movies.replace_one({}, watched_movies_document)
    return
```

### The Backend Code:

```
# command to rate a movie after watching it. The movie must be in the collective watched list for ratings to take effect, otherwise an error message will be displayed. Ratings will implicitly be out of the 10 scale.
# *rate <movieTitle> <rating out of 10>
@bot.command(name='rate', help='Rates a movie after watching it')
async def rateMovie(ctx):
    # get user id of who is rating
    user_id = str(ctx.author.id)  # get the user's discord id
    user_discord_name = ctx.author.display_name

    full_command = ctx.message.content  # the raw text that triggered this command
    RATE_MOVIE = re.compile(r'^\*rate (.*) (\d*)$', re.IGNORECASE)  # regex to get the movie name and the rating
    match = re.match(RATE_MOVIE, full_command)  # match the regex to the full command

    if match is None:
        await ctx.send('Invalid command format. Should be "*rate <movieTitle> <rating out of 10>"')
        return
    else: # successfully matched
        movie_name = match.group(1) # the first group of the match is the movie title
        new_rating = float(match.group(2)) # the second group of the match is the rating

        if not haveWatchedBefore(movie_name):  # check if movie has been watched before
            await ctx.send(f"Y'all have not watched {movie_name} before")
            return

        if not isValidRating(new_rating):
            await ctx.send(f"Rating must be between 0 and 10")
            return

        # get user's rating for the movie if it exists already
        old_user_rating = getUserRating(user_id, movie_name)
        # set the user's rating for the movie in the database
        addUserRating(user_id, movie_name, new_rating)

        if old_user_rating is None: # user has not rated before
            await ctx.send(f"{user_discord_name} rated {movie_name} {new_rating}/10")
        else:
            await ctx.send(f"{user_discord_name} updated their rating for {movie_name} from {old_user_rating}/10 to {new_rating}/10")
        
    return
```