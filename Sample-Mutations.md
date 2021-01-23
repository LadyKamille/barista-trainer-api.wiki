# Authorization Mutations
## Sign Up
```
mutation signUp($attributes: UserInput!) {
  signUp(attributes: $attributes) {
    user {
      createdAt
      id
      firstName
      lastName
      name
      token
      updatedAt
      email
    }
  }
}
```

Query Variables
```
{
 "attributes": {
  "email": "test@test.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "password": "$pAssword1",
  "passwordConfirmation": "$pAssword1"
},
```

## Login
```
mutation login($email: String!, $password: String!) {
  login(email: $email, password: $password) {
    user {
      id
      firstName
      lastName
    }
  }
}
```

Query Variables
```
{
  "email": "test@test.com",
  "password": "$pAssword1"
}
```