This lists all endpoints available concerning authentication.

|Endpoint         |Method|
|-----------------|------|
|/auth            |GET   |
|/auth/login      |GET   |
|/auth/logout     |GET   |
|/auth/checkStatus|GET   |

## Check if security is enabled

    GET /auth

Curl command

    curl -X GET -H "Content-type: application/json"  http://<host>:8090/auth

## Arbitrary login point that returns the name of current user

    GET /auth/login

Curl command

    curl -X GET -H "Content-type: application/json"  http://<host>:8090/auth/login

## Delete session of current user

    GET /auth/logout

Curl command

    curl -X GET -H "Content-type: application/json"  http://<host>:8090/auth/logout

## Check if backend is running

    GET /auth/checkStatus

Curl command

    curl -X GET -H "Content-type: application/json"  http://<host>:8090/auth/checkStatus