# Task 2: Add to User Watch List

For this task, it was necessary to create _**2 functions**_: one to link the backend to database and one to link the frontend to backend. 

### The Infrastucture Code: 

    # adds the movie name to a user's watch list; user identified by the user id
    def addToWatchList(discord_id, movie_name): 
        client = getMongoClient()
        db = client["MovieBot"]
        users = db["Users"]

        # get the document for the user as a Python dictionary
        user_document = users.find_one({"discord_id": discord_id})
        user_document["watch_list"].append(movie_name)

        # this new document will replace the old document
        users.replace_one({"discord_id": discord_id}, user_document)
        return

### The Backend Code:

    # command to add a movie to a user's watch list, stored in MongoDB
    # *addMovie <movieTitle>
    @bot.command(name='addMovie', help='Adds a movie to your watch list')
    async def addMovie(ctx):  # ctx is the context of the command
        # you might be making a call to TMDB API to check if movie exists
        # if it does, you might be making a call to the MONGODB API to add the movie name to the database

        user_id = str(ctx.author.id)  # get the user's discord id

        user_discord_name = ctx.author.display_name  # get the user's discord name

        full_command = ctx.message.content  # the raw text that triggered this command
        ADD_MOVIE = re.compile(r'^\*addMovie (.*)$', re.IGNORECASE)  # regex to get the movie name
        match = re.match(ADD_MOVIE, full_command)  # match the regex to the full command
    
        # get the first group of the match
        if match is None:
            await ctx.send('Invalid command format. Should be "*addMovie <movieTitle>"')
            return
        else:
            # send the movie name to the discord channel
            movie_name = match.group(1) # the first group of the match is the movie title

            # check if the movie exists in the TMDB database
            if not movieExists(movie_name):
                await ctx.send(f'"{movie_name}" is not a valid movie title')
                return

            #check if movie exists in the user's watch list
            if isInUserWatchList(user_id, movie_name):
                await ctx.send(f'{movie_name} is already in your watch list') # error message for the user
                return
            else:
                addToWatchList(user_id, movie_name)  # add the movie to the user's watch list
                success_string = f'Successfully added {movie_name} to {user_discord_name}\'s watch list'
                await ctx.send(success_string)  # send the success message to the discord channel