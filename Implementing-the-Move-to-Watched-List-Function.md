# Task 6: Has a movie been watched? Time to take it off your watch list, add it to the collective watched list, and give your friend a turn to pick!

### The Infrastructure Code (5 functions):
1. _**getWhoseTurn()**_ - this method determines which user is next in the round robin selection, returns the user document as a Python dictionary

2. _**isInUserWatchList(user_id, movie_name)**_ - this method returns whether a movie name is inside a user's watch list; user is identified by the user id

3. _**moveFromUserWatchListToWatched(user_id, movie_name)**_ - this method moves a movie from a user's watch list to the collective watched list

4. _**updateWhoseTurn()**_ - this method updates the round robin selection 

5. _**addWatchedMovie(movie_name)**_ - adds a movie to the collective watch list. Ratings will be empty initially




### The Backend Code:

    # command to move movie from watch list to watched list; this command also switches the turn to the next person
    # *watched <movieTitle>
    @bot.command(name='watched', help='Moves a movie from your watch list to your watched list')
    async def watched(ctx):
        user_id = str(ctx.author.id)  # get the user's discord id

        if user_id != getWhoseTurn()['discord_id']:
            await ctx.send(f'It is not your turn to pick a movie, {ctx.author.display_name}')
            return

        user_discord_name = ctx.author.display_name  # get the user's discord name

        full_command = ctx.message.content  # the raw text that triggered this command
        WATCHED_MOVIE = re.compile(r'^\*watched (.*)$', re.IGNORECASE)  # regex to get the movie name

        match = re.match(WATCHED_MOVIE, full_command)  # match the regex to the full command
    
        # get the first group of the match
        if match is None:
            await ctx.send('No movie to be moved')
            return
        else:
            # send the movie name to the discord channel
            movie_name = match.group(1) # the first group of the match is the movie title

        # check if movie exists in user list, and move to watched list if it does, else add externally without consuming a turn (mutual agreement)
        if isInUserWatchList(user_id, movie_name):
            moveFromUserWatchListToWatched(user_id, movie_name)  # move the movie from the user's watch list to the watched list
            success_string = f'Successfully moved {movie_name} from {user_discord_name}\'s watch list to watched list'
            await ctx.send(success_string)  # send the success message to the discord channel
            updateWhoseTurn()  # update whose turn it is to pick a movie
            next_turn = getWhoseTurn()["display_name"]  # get the new person whose turn it is to pick a movie
            await ctx.send(f'It is now {next_turn}\'s turn to pick a movie')  # send the new person whose turn it is to pick a movie
        else:
            # Movie is on neither watch list, but is mutually agreed upon, so add it to the watched list, without consuming a turn
            addWatchedMovie(movie_name)  # add the movie to the watched list
            await ctx.send(f'{movie_name} has been added to the watched list') # the movie doesn't have to be in the watch list to be picked
