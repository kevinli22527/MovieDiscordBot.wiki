# Task 4: Remove a Movie from User Watch List

Do you ever want to watch a movie one day and not the next? This function allows a user to remove an accidentally added movie from their watch list.

### The Infrastructure Code:

    # this method removes a movie from inside a user's watch list
    def removeFromUserWatchList(discord_id, movie_name):
        client = getMongoClient()
        db = client["MovieBot"]
        users = db["Users"]

        # get the document for the user as a Python dictionary
        user_document = users.find_one({"discord_id": discord_id})
        watch_list = user_document["watch_list"]
        watch_list.remove(movie_name)

        # this new document will replace the old document
        users.replace_one({"discord_id": discord_id}, user_document)
        return

### The Backend Code:

    # command to remove a movie from a user's watch list, stored in MongoDB
    # *removeMovie <movieTitle>
    @bot.command(name='removeMovie', help='Removes a movie from your watch list')
    async def removeMovie(ctx):
        user_id = str(ctx.author.id)  # get the user's discord id

        user_discord_name = ctx.author.display_name  # get the user's discord name

        full_command = ctx.message.content  # the raw text that triggered this command
        REMOVE_MOVIE = re.compile(r'^\*removeMovie (.*)$', re.IGNORECASE)  # regex to get the movie name
        match = re.match(REMOVE_MOVIE, full_command)  # match the regex to the full command
    
        # get the first group of the match
        if match is None:
            await ctx.send('Invalid movie to be added')
            return
        else:
            # send the movie name to the discord channel
            movie_name = match.group(1) # the first group of the match is the movie title

            #check if movie exists in the database, and remove it if it does
            if isInUserWatchList(user_id, movie_name):
                removeFromUserWatchList(user_id, movie_name)  # remove the movie from the user's watch list
                success_string = f'Successfully removed {movie_name} from {user_discord_name}\'s watch list'
                await ctx.send(success_string)  # send the success message to the discord channel
            else:
                await ctx.send(f'{movie_name} is not in your watch list') # error message for the user