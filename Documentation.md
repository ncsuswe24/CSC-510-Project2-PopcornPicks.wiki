## "What" Docs
This page documents all the new functionality in this iteration of PopcornPicks.

## Backend
All Existing backend function documentation can be found [here](https://github.com/tanmaypardeshi/CSC-510-Project3-PopcornPicks/wiki/Backend).
New backend features are documented below:
### [Like()](https://github.com/ncsuswe24/CSC-510-Project2-PopcornPicks/blob/dev/app/src/models.py#L78)
This class creates a database to track the user's likes related to a specific movie. It tracks details like user id and movie id to associate a like with the user and movie. If the movie is likes the counter increments the value.
### [like_movie()](https://github.com/ncsuswe24/CSC-510-Project2-PopcornPicks/blob/dev/app/src/routes.py#437)
Added a new route to the backend that handles likes and dislikes for a movie. Users can now click the button to see their film's like or dislike increment. It also disallows for duplicates. Additionally, the user's response gets returned as a JSON response.
### [recommend_for_new_user(user_rating, selected_genre, selected_year)](https://github.com/ncsuswe24/CSC-510-Project2-PopcornPicks/blob/dev/app/src/item_based.py#L28)
Generates a list of recommended movie titles for a new user based on their movie selections and filter options.
This method makes use of pre-computed, static movie embeddings, which is stored here, to make movie suggestions. It computes the average of the user selected movies' embeddings, which are weighted by their user ratings, and then compares this to every other vector in the store using a cosine similarity test to return the top 9 most similar matches. These matches are also filtered by genre/year as specified.


## Frontend
All Existing frontend function documentation can be found [here](https://github.com/tanmaypardeshi/CSC-510-Project3-PopcornPicks/wiki/Frontend).
New frontend features are documented below:
### [New Buttons](https://github.com/ncsuswe24/CSC-510-Project2-PopcornPicks/blob/dev/app/src/templates/movie.html)
Added the new like and dislike button to each movie!
![image](https://github.com/user-attachments/assets/269af023-3eae-4651-8f07-6be93f50b3b9)

### [Sort by Runtime](https://github.com/ncsuswe24/CSC-510-Project2-PopcornPicks/blob/master/app/src/templates/search.html)

Added a dropdown menu to sort predicted movie recommendations by runtime.
Options include:
"Shortest to Longest"
"Longest to Shortest"
Sorting dynamically updates the displayed movie cards.

<img width="1436" alt="Screenshot 2024-11-26 at 11 20 08 PM" src="https://github.com/user-attachments/assets/e08a5d9b-8d24-44bd-b7c0-dd8f46e08a63">


