# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Products

* A logged in user may delete one of their own products, removing it from the list of visible products without causing a refresh/redirect.

  * `DELETE /api/products/:id`

