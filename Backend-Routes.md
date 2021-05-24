## Session API Routes
#### Log in 
* Post, with credentials and validators
#### Log out
* Method: Delete, destroys cookies and re-routes
#### Restore session
* Method: Get, restores with cookies

## User API Routes
#### Sign up
* Method: Post, with validations
#### Cellar
* Method: Get, Shows the user's cellar on their page.
* Method: Post, adds a wine to the user's cellar
* Method: Delete, removes a wine from the cellar

## Wine API Routes
#### Wine
* Method: Get, shows the specific wine and its corresponding information, including reviews
* Method: Get, shows all of the wines searched by category

#### Reviews (CRUD)
* Method: Post, creates a review
* Method: Get, read the review
* Method: Put, update a review
* Method: Delete, deletes a review



