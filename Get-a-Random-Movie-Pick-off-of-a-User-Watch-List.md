# Task 11: Randomly Select a Movie off of User's Watch List

This task allows the user whose turn it is to let the bot choose any movie on their watchlist. This is intended to assist in shortening the time to pick a movie since sometimes there are too many good choices to try to pick just one.

### The Infrastructure Code: 

_No new code was created for this task, **getWhoseTurn()** was reused_

### The Backend Code:

```
# command to get a random movie from the watchlist of the person whose turn it is to pick a movie
# *pick
@bot.command(name='pick', help='Picks a random movie from the watchlist of the person whose turn it is to pick a movie')
async def pickMovie(ctx):

    whose_turn = getWhoseTurn()

    turn_user_id = whose_turn["discord_id"]
    turn_user_discord_name = whose_turn["discord_name"]
    turn_user_watch_list = whose_turn["watch_list"]

    if len(turn_user_watch_list) == 0:
        await ctx.send(f'{turn_user_discord_name} has no movies in their watch list')
        return
    else:
        random_pick = random.choice(turn_user_watch_list)
        await ctx.send(f'Random next pick for {turn_user_discord_name} is {random_pick}')
```

