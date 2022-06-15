RPE10 uses the following API routes:

## Authentication
* `GET /api/auth/`
* `POST /api/auth/login`
* `GET /api/auth/logout`
* `POST /api/auth/signup`
* `GET /api/auth/unauthorized`

## Users
* `GET /api/users/`
* `GET /api/users/:id`
* `PUT /api/users/:id`
* `POST /api/users/:id/block`

## Blocks
* `GET /api/block/:id`
* `PUT /api/block/:id`
* `DELETE /api/block/:id`
* `POST /api/block/:id/weeks`

## Weeks
* `GET /api/week/:id`
* `DELETE /api/week/:id`
* `POST /api/week/:id/days`

## Days
* `GET /api/day/:id`
* `POST /api/day/:id`
* `PUT /api/day/:id`
* `DELETE /api/day/:id`
* `POST /api/day/:id/exercises`

## Exercises
* `GET /api/exercise/:id`
* `PUT /api/exercise/:id`
* `DELETE /api/exercise/:id`