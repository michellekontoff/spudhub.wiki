# User-facing routes

## `/login`

### Log in page

This page displays a login form

* `GET /users/login`
* `POST /users/login`
* `GET /users/signup`       Reroutes to sign up form 


## `/signup`

This page displays a signup form.

### Sign up page

* `GET /users/signup`
* `POST /users/signup`
* `GET /users/login`         Reroutes to log in form 
* `POST /users/login`
                         
## `/` 

This page displays the five most recent stories and their claps, as well as a navigation bar with login/signup or logout buttons.  Each story can be clicked on to view its specified page.

* `GET /`
* `GET /stories/new`       (logged in)
* `GET /stories/:id`        view that exact story
* `GET /users/login`         log in
* `GET /users/signup`        sign up
* `POST /users/logout`       log out referesh 
* `GET /users/:id`
