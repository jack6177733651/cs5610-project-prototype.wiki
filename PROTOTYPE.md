### API:
We are using the omdb API (http://www.omdbapi.com/?apikey=[yourkey]&), which fetches movie information via http GET queries.

### The search criteria:
In the homepage there is a search bar where you can enter the title of a movie and hitting the search button will result in a fetch for the endpoint http://www.omdbapi.com/?apikey=[yourkey]&s=${title that you entered}. 

For example, you can enter "the thing" and hit the search button

### Summary results:
After entering a title and clicking on the search button a list of 10 movies that match/partially match the title that you entered will pop up.

For example, the search for "the thing" produces:
* The Thing
* The Thing
* Do the Right Thing
* The Sweetest Thing
* The Thing from Another World
* The Sure Thing
* I Am the Pretty Thing That Lives in the House
* The Last Thing He Wanted
* The Next Best Thing
* A Funny Thing Happened on the Way to the Forum

### Details results:
Clicking on any of the movies in the search list will navigate you to the details page for that movie. This information comes from another fetch call (https://www.omdbapi.com/?apikey=4dc3a14a&i=${movieId}). This page describes the movie in more detail, giving information such as the movie's release year, genre, director, actors, a summary, and a poster image.

### Heroku Link to prototype:
https://eerie-mausoleum-50289.herokuapp.com/
 
