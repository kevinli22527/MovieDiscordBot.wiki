# Stretch Goal 2

Next Pick offers the functionality to search for and display related movies using a movie title. The command takes as input a movie title, and finds the top related movies to it. This is done through interfacing with the TMDB API. The command structure is *related <movie title>.

### The Infrastructure Code:
```
# gets recommendations based on previously watched movie
def get_recommendations(movie_title):
    #get id of movie
    search_results = movie.search(movie_title)
    if (len(search_results) == 0):
        return None
    else:
        movie_id = search_results[0].id
    #get recommendations
    recommendations = movie.recommendations(movie_id)
    result_list = []
    for recommendation in recommendations:
        result_list.append(recommendation.title)
    return result_list
```

### The Backend Code:
```
# command to search for related movies using a movie title
# *related <movieTitle>
@bot.command(name='related', help='Searches for movies related to a movie title')
async def related(ctx):
    user_id = str(ctx.author.id)
    RELATED = re.compile(r'^\*related (.*)$', re.IGNORECASE)
    full_command = ctx.message.content
    match = re.match(RELATED, full_command)
    if match is None:
        await ctx.send('No movie title specified')
        return
    else:
        movie_title = match.group(1)

        movie_list = get_recommendations(movie_title)
        if len(movie_list) == 0:
            await ctx.send('Movie name is probably invalid')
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
