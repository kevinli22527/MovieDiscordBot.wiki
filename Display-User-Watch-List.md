# Task 3: Allow Users to see their watchlists

For this task, It was necessary to pull the watchlist out of the user dictionary and format it to make it easier to read.

### The Infrastructure Code:

    # this method returns all of the movies inside a user's watch list
    def getUserWatchList(discord_id):
        client = getMongoClient()
        db = client["MovieBot"]
        users = db["Users"]

        # get the document for the user as a Python dictionary
        user_document = users.find_one({"discord_id": discord_id})
        watch_list = user_document["watch_list"]
        return watch_list

### The Backend Code:

    # command to display a user's watch list
    # *watchList
    @bot.command(name='list', help='Displays your watch list')
    async def list(ctx):
        user_id = str(ctx.author.id)  # get the user's discord id

        user_discord_name = ctx.author.display_name  # get the user's discord name

        full_command = ctx.message.content  # the raw text that triggered this command
        watch_list = getUserWatchList(user_id)  # get the user's watch list from the database

        # send the user's watch list to the discord channel
    
        response = f"{user_discord_name}'s watch list:\n"
        num = 1
        for movie_name in watch_list:
            response += str(num) + ") " + movie_name + "\n"
            num += 1

        if response != f"{user_discord_name}'s watch list:\n":
            await ctx.send(response)  # send the watch list to the discord channel
        else:
            # if the user's watch list is empty, send a message to the discord channel
            await ctx.send(f'{user_discord_name}\'s watch list is empty') # error message for the user