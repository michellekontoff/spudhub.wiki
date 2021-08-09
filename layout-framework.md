# User-facing routes


## `/login`

This page displays a login form

* `GET /users/login`
* `POST /users/login`
* `GET /users/signup`       Reroutes to sign up form 


## `/signup`

This page displays a signup form.

* `GET /users/signup`
* `POST /users/signup`
* `GET /users/login`         Reroutes to log in form 
* `POST /users/login`
                         
## `/` 

This page displays..

* `GET /`
* `GET /stories/new`       (logged in)
* `GET /stories/:id`        view that exact story
* `GET /users/login`         log in
* `GET /users/signup`        sign up
* `POST /users/logout`       log out referesh 
* `GET /users/:id`
