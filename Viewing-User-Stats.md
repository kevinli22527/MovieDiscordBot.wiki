# Task 10: Viewing User Stats

This task was implemented so that a person can view how many turns they've yielded and their watchlist.

### The Infrastucture Code:

_No additional code was needed for this task_ 

### The Backend Code:

```
# command to display a user's movie stats, such as their watch list and the number of turns they have yielded
@bot.command(name='stats', help='Displays the stats of a user')
async def stats(ctx):
    user_id = str(ctx.author.id)  # get the user's discord id
    user_info = get_user_info(user_id)  # user info contains a dictionary of the user's info
    comma_separated_watch_list = ", ".join(user_info["watch_list"])  # convert the user's watch list to a comma separated string
    await ctx.send(f'{ctx.author.display_name}\'s stats:\nWatch list: {comma_separated_watch_list}\nTurns Yielded: {user_info["turns_yielded"]}')
```
