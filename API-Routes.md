# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User

  * `GET /api/users/:id`

  * `POST /api/users/:id`

  * `DELETE /api/users/:id`

## Products

* A logged in and logged out user can get list of visible products without causing a refresh/redirect.

  * `GET /api/products/`

* A logged in user may create a product listing without causing a refresh/redirect.

  * `POST /api/products/:id`

* A logged in user may delete one of their own products, removing it from the list of visible products without causing a refresh/redirect.

  * `DELETE /api/products/:id`

## Orders

* A logged in and logged out user can get list of products in their shopping cart without causing a refresh/redirect.

  * `GET /api/orders/`

* A logged in user may update their shopping cart without causing a refresh/redirect.

  * `POST /api/orders/:id/products/:id`

* A logged in user may delete an item from their shopping cart without causing a refresh/redirect.

  * `DELETE /api/orders/:id/products/:id`


