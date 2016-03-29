
# Authentication

The authentication API is used to login users into DonorOnCall. 

##### Endpoint 

`POST http://app.donoroncall.com/api/signin`

The body is expected to be `x-www-form-urlencoded`.Email and password are base64 encoded

`{
  emailid:"prashanth@gmail.com",
  password :"prashanth123"
}`
##### Response 200

```JSON
{
    "access_token": "7ffab40dccdec42f6040fa927fdd05a4",
    "user_id": "Apxxxxxxxxxxxxxxx",
    "email": "user@email.com",
    "user_type":"donro/recipient"
}
```

#### For unsuccessfull Login

```JSON
{
"error_message":"Unable to authenticate wrong email and pwd "
}
```
