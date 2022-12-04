# Task 5: Allows the Bot to inform users whose turn it is when asked

Can't remember who gets to pick the next movie? NextPick will let you know!

### The Infrastructure Code:

    # this method determines which user is next in the round robin selection, returns the user document as a Python dictionary
    def getWhoseTurn():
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
        return user_document

### The Backend Code: 

    # command to display whose turn it is to pick a movie
    # *whoseTurn
    @bot.command(name='whoseTurn', help='Displays whose turn it is to pick a movie')
    async def whoseTurn(ctx):
        whose_turn = getWhoseTurn()["discord_name"]
        await ctx.send(f'It is {whose_turn}\'s turn to pick a movie')