# Cookies

The user is authenticated by cookes sent with the request.

| Name | Value |
| ---- | ----- |
| bggusername | User name on BoardGameGeek.com |
| bggpassword | hashed password, bytes converted to ASCII |

# Retrieving cookies

The correct values can be retrieved by sending a request to the login URL. The cookies are transmitted in the `Set-Cookie` HTTP response header.

| Method | URL | Content-Type |
| ------ | --- | ------------ |
| `POST` | https://boardgamegeek.com/login | `application/x-www-form-urlencoded` |

## Request Parameters

| Parameter Name | Value |
| -------------- | ----- |
| lasturl        | `/`     |
| username       | User name |
| password       | Password | 