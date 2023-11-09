# HTML
 * `GET /` - `MainPageController#FrontendIndex`

# API Endpoints
## `users`  
 * `POST /api/users` - Sign up a new user.

## `session`
 * `GET /api/session` - Restore Session. 
 * `POST /api/session` - Login.
 * `DELETE /api/session` - Logout.

## `items`
 * `GET /api/items` - Return items filtered by params.
 * `GET /api/items/:itemId` - return a specific item based on it's id.
 
## `reviews`
 * `POST /api/reviews` - Create a new review.
 * `DELETE /api/reviews/:id` - Delete a specific review.
 * `PUT /api/reviews/:id` - Edit a specific review.

## `cart_items`
 * `POST /api/cart_items/` - Add an item into the user's cart.
 * `DELETE /api/cart_items/:id` - Remove item from the user's cart.
 * `PUT /api/cart_items/:id` - Change certain properties of the item aka change quantity of item.

 