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