# Frontend pages
| Path              | Destination    | Contents                                                             |
|-------------------|----------------|----------------------------------------------------------------------|
| `/`               | Homepage       | Users see their dashboard, guests see interactive landing page       |
| `/signin`         | Sign in form   | redirects to `/` when signed in                                      |
| `/signup`         | Sign up form   | redirects to `/` when signed in                                      |
| `/browse`         | Browse poems   | renders a collection of recently published works (scroll)            |
| `/editor`         | Demo editor    | try out the editor even if you don't have an account                 |
| `/drafts/:id`     | Edit draft     | view/edit a draft (only available if the poem belongs to the user)   |
| `/works/:id`      | View poem      | View and replay a published poem                                     |
| `/author/:id`     | User profile   | Displays user info, published works, and saved collection            |