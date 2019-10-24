[Routes folder](https://github.com/ngalvin93/kirkland-signature-gram/tree/master/routes) 

Maybe test with Postman?

## GET `/`

domain.com/

Should this be a feed of all photos? Or should we have a `/feed/` or `/gallery/` route?

## GET `/[user]/`

domain.com/:user

This loads the user's profile and photos.

## GET `/login/`

domain.com/account/login

This gets the login form.

## POST `/login/`

domain.com/account/login

This submits login info from the form.

## GET `/register/`

domain.com/account/register

This gets the register form.

## POST `/register/`

domain.com/account/register

This submits the register form info.

## POST `/upload/`

domain.com/upload

This adds the gram to the logged-in user's feed.

## GET `/success/`?

## GET `/error/`?

## GET `/accounts/edit`

## POST `/accounts/edit`

