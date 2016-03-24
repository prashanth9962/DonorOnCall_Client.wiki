
# Authentication

The authentication API is used to login users into DonorOnCall. 

##### Endpoint 

`POST http://app.domain.com/api/signin`

The body is expected to be `x-www-form-urlencoded`

##### Response 200

```JSON
{
    "access_token": "7ffab40dccdec42f6040fa927fdd05a4",
    "user_id": "Apxxxxxxxxxxxxxxx",
    "email": "user@email.com"
}