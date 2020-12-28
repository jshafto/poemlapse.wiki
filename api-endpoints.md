# API Endpoints
| Path                             | Method   | Result                           |
|----------------------------------|----------|----------------------------------|
| `/api/session/signup`            | `POST`   | create account                   |
| `/api/session/login`             | `POST`   | login                            |
| `/api/session/logout`            | `POST`   | logout                           |
| `/api/users/me/works`            | `GET`    | current user's published works   |
| `/api/users/me/saved`            | `GET`    | current user's saved works       |
| `/api/users/me`                  | `PUT`    | update user info & bio           |
| `/api/users/:userid`             | `GET`    | get user profile                 |
| `/api/drafts`                    | `GET`    | current user's drafts            |
| `/api/drafts`                    | `POST`   | creates a new draft              |
| `/api/drafts/:draftid`           | `PUT`    | edit draft                       |
| `/api/drafts/:draftid`           | `GET`    | get draft                        |
| `/api/drafts/:draftid`           | `DELETE` | delete draft                     |
| `/api/drafts/:draftid/works`     | `POST`   | publish a draft                  |
| `/api/drafts/:draftid`           | `PUT`    | creates a new draft              |
| `/api/works`                     | `GET`    | get all works                    |
| `/api/works/:workid`             | `GET`    | get a published work             |
| `/api/works/:workid`             | `DELETE` | unpublish a work                 |
| `/api/works/:workid/saved`       | `POST`   | save a work                      |
| `/api/works/:workid/saved`       | `DELETE` | unsave a work                    |

