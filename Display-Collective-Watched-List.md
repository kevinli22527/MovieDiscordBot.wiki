# Task 6: Allow Users to see the movies that they have enjoyed/suffered through together

### The Infrastructure Code: 

    # this method returns the collective watched list, as a list of dictionaries
    def displayWatchedMovies():
        client = getMongoClient()
        db = client["MovieBot"]
        watched_movies = db["WatchedMovies"]

        # get the document for the watched movies as a Python dictionary
        watched_movies_document = watched_movies.find_one({})
        watched_list = watched_movies_document["watched_list"]
        return watched_list

### The Backend Code:

    # command to display the watched list
    # *watchedList
    @bot.command(name='watchedList', help='Displays the watched list')
    async def watchedList(ctx):
        user_id = str(ctx.author.id)  # get the user's discord id

        user_discord_name = ctx.author.display_name  # get the user's discord name

        full_command = ctx.message.content  # the raw text that triggered this command
        watched_list = displayWatchedMovies()  # get the watched list from the database

        response = "Movies Watched:\n"
        num = 1
        for movie_data in watched_list:
            movie_name = movie_data['nameOfMovie']
            response += str(num) + ") " + str(movie_name) + "\n"
            num += 1

        if len(watched_list) > 0:
            await ctx.send(response)  # send the watched list to the discord channel
        else:
            # if the watched list is empty, send a message to the discord channel
            await ctx.send('No movies have been watched yet! Time to pick something good!') # error message for the user