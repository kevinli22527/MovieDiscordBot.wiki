# Stretch Goal 1

Searching by Genre allows Users to see new and popular movies in the different categories.

### The Infrastructure Code:

```
# this method gets the english named genres of a movie specified by movie id, returns a list of strings
def getGenres(movie_name):
    search_results = movie.search(movie_name)
    if (len(search_results) == 0):
        return None
    else:
        first_result = search_results[0]
        genre_ids = first_result.genre_ids

        # map genre_ids to a list of string genres
        genres = []
        for genre_id in genre_ids:
            genres.append(ID_TO_GENRE[genre_id])
        return genres


# this method searches movies by genre names, refer to documentation for a list of valid genre names
def searchMoviesByGenre(genre_name):
    genre_id = GENRE_TO_ID[genre_name.lower()]
    search_results = discover.discover_movies({'with_genres': genre_id})
    result_list = []
    for result in search_results:
        result_list.append(result.title)
    return result_list
```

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

