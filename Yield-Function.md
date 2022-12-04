# Task 8: Allow a User to Yield a turn

If a User doesn't have a movie in mind to watch, they can yield their turn so the next in line can pick

### The Infrastructure Code:

_This function calls upon the updateWhoseTurn() function_

    # this method allows a user to yield a turn selecting the movie. discord id identifies the user
    def yieldYourTurn(discord_id):
        client = getMongoClient()
        db = client["MovieBot"]
        logistics = db["Logistics"]
        users = db["Users"]

        # get the document for the logistics as a Python dictionary
        logistics_document = logistics.find_one({})
        whose_turn = logistics_document["whose_turn"]
        user_ids = logistics_document["users"]
        # get discord id of the user whose turn it is
        user_id = user_ids[whose_turn]
        # get the user discord name
        user_document = users.find_one({"discord_id": user_id})
        # update the turns yielded
        user_document["turns_yielded"] += 1
        # update the user document
        users.replace_one({"discord_id": user_id}, user_document)
        # update the round robin selection
        updateWhoseTurn()


### The Backend Code:

    # command to yield a user's turn to pick a movie
    # *yield
    # Leaving the yield turn function as simply a counter for now
    @bot.command(name='yield', help='Yields your turn to pick a movie')
    async def yieldTurn(ctx):
        user_id = str(ctx.author.id)  # get the user's discord id

        # ensure that non-turn people can't yield the turns of others
        if getWhoseTurn()["discord_id"] == user_id:  # right person to yield the turn
            yieldYourTurn(user_id)
            await ctx.send(f'{ctx.author.display_name} has yielded their turn to pick a movie')
        else: # wrong person to yield the turn
            await ctx.send('It is not your turn to pick a movie') # error message for the user
