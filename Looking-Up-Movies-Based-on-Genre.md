# Stretch Goal 1

Searching by Genre allows Users to see new and popular movies in the different categories.

### The Infrastructure Code:

None needed since it doesn't access the MongoDB database

### The Backend Code:

```
# command to search for movies by genre
# *genre <genre>
@bot.command(name='genre', help='Searches for movies by genre. Valid genres are:\n Action, Adventure, Animation, Comedy, Crime, Documentary, Drama, Family, Fantasy, History, Horror, Music, Mystery, Romance, Science Fiction, TV Movie, Thriller, War, Western')
async def genre(ctx):
    user_id = str(ctx.author.id)
    GENRE = re.compile(r'^\*genre (.*)$', re.IGNORECASE)
    full_command = ctx.message.content
    match = re.match(GENRE, full_command)
    if match is None:
        await ctx.send('No genre specified')
        return
    else:
        genre = match.group(1)

        if genre not in [entry.lower() for entry in GENRE_TO_ID.keys()]:
            await ctx.send('Invalid genre. See documentation for valid genres')
            return

        movie_list = searchMoviesByGenre(genre)
        if len(movie_list) == 0:
            await ctx.send('No movies found')
            return
        else:
            response = "Movies Found:\n"
            num = 1
            for movie in movie_list:
                response += str(num) + ") " + str(movie) + "\n"
                num += 1
            await ctx.send(response)
            return
```

