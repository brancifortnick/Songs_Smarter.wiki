# Routes


## Log-in
### ```/api/users/log-in```
* POST
  * Authenticate a user 
  * Redirect to the Home Page

## Sign-up
### ```/api/users/sign-up```
* POST
  * This route will register a new user(unique) 
  * Redirect to the Sign-Up Page

## Comments
 ### ```/api/songs/comments ```
* GET
  * Retrieve all comment(s) on specific song.
* POST
  * Create and write comment(s) on a specific song.
* PUT/PATCH
  * edit comment on an individual song.
* DELETE
  * remove a comment(s) on an individual song.

## Purchased/Wishlist
 ### ```/api/songs/stems/wishList```
* GET
  * This route will retrieve the song or stem a user has purchased 
* POST
  * Add either a song or a stem to the Purchased/Wishlist Page.
* DELETE
  * This route will remove the song(s) or stem(s) a user has marked as "Add to Wishlist".

## My Stems
 ### ```/api/myStems/purchased ```
* GET
  * Retrieve the song(s) or stem(s) a user has previously added to their Purchased/Wishlist Page.
* POST
  * Add the song(s) or stem(s) a user has marked as ("Add to Wishlist" || "Add to Cart") into their Purchase/Wishlist Page.
* DELETE
  * Destroy the song(s) or stem(s) a user has "Added to their Wishlist" from their Purchase/Wishlist Page.
