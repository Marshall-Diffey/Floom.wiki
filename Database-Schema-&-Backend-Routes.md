# Database Schema
[[https://github.com/Marshall-Diffey/Floom/blob/main/Images/Database_schema.PNG|alt=Database_schema]]

# Backend Routes
### Users
`GET /api/auth`
- Authorize user

`PUT /api/auth`
- Update user account information

`POST /api/auth/login`
- Login user

`GET /api/auth/logout`
- Logout user

`POST /api/auth/signup`
- Sign up for account

`GET /api/auth/unauthorized`
- Flask-login authentication failure

### Accounts
`POST /api/accounts`
- Create bank account

`GET /api/accounts/:id`
- View bank account

`PUT /api/accounts/:id`
- Update bank account

`DELETE /api/accounts/:id`
- Delete bank account

### Budgets
`POST /api/budgets`
- Create budget

`GET /api/budgets/:id`
- View budget

`PUT /api/budgets/:id`
- Update budget

`DELETE /api/budgets/:id`
- Delete budget

### Transactions
`POST /api/accounts/:id/transactions`
- Create bank account transaction

`GET /api/accounts/:id/transactions/:id`
- View bank account transaction

`PUT /api/accounts/:id/transactions/:id`
- Update bank account transaction

`DELETE /api/accounts/:id/transactions/:id`
- Delete bank account transaction

### Items
`POST /api/budgets/:id/items`
- Create budget item

`GET /api/budgets/:id/items/:id`
- View budget item

`PUT /api/budgets/:id/items/:id`
- Update budget item

`DELETE /api/budgets/:id/items/:id`
- Delete budget item



