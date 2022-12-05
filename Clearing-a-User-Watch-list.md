# Task 13: Clearing a User Watch List

In Case a user adds a bunch of movies they decide they don't want to watch.

### The Infrastructure Code:

```
# this method clears the watch list of a the user referenced by the user id
def clear_watch_list(discord_id):
    client = getMongoClient()
    db = client["MovieBot"]
    users = db["Users"]

    # get the document for the user as a Python dictionary
    user_document = users.find_one({"discord_id": discord_id})
    user_document["watch_list"] = []

    # this new document will replace the old document
    users.replace_one({"discord_id": discord_id}, user_document)
    return
```

### The Backend Code:

```
# command to remove all movies from a user's watch list, stored in MongoDB
# *clear
@bot.command(name='clear', help='Clears your watch list')
async def clear_watch_list(ctx):
    user_id = str(ctx.author.id)  # get the user's discord id

    user_discord_name = ctx.author.display_name  # get the user's discord name

    full_command = ctx.message.content  # the raw text that triggered this command
    REMOVE_MOVIE = re.compile(r'^\*clear$', re.IGNORECASE)  # regex to match the clear command
    match = re.match(REMOVE_MOVIE, full_command)  # match the regex to the full command
    
    # get the first group of the match
    if match is None:
        await ctx.send('Syntax for clear is "*clear"')
        return
    else:
        # clear the user's watch list
        clear_watch_list(user_id)
        success_string = f'Successfully cleared {user_discord_name}\'s watch list'
        await ctx.send(success_string)  # send the success message to the discord channel
```