# Welcome to the MovieDiscordBot wiki!

This is a movie to help Megan learn the basics of software engineering in order to further her job search. We decided to make a discord movie bot since we love watching movies together, but have a hard time agreeing upon what movie to watch. The bot allows us to make a list of movies to watch individually so that we remember what to watch when it is our turn to pick. It also keeps track of whose turn it is to pick a movie, so that there are no arguments about who got to pick last time. 

## The system requirements are:
1. Add movies to our individual "want to watch" lists
2. Move watched movies to the collective watched list
3. Allow movie watchers to rate the watched movies
4. Get the genre, whether it's been watched, watcher ratings, and where to watch (_Stretch Goal_)
5. Able to run the program through discord
6. Be able to randomly select movies from user watchlist
7. Be able to search for similar movies from the user list or streaming service (_Stretch Goal_)
8. Be able to remove movies from the "want to watch list"

## The system design uses:
1. Mongo DB for the Database
2. Python for the backend
3. Discord for the frontend
4. TMDB to get valid movies
5. AWS to run NextPick (_Stretch Goal_)