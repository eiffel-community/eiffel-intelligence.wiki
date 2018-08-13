This lists all endpoints available concerning authentication.

|Endpoint|Description                 |Command                                                                 |
|--------|----------------------------|------------------------------------------------------------------------|
|/auth   |Check if security is enabled|curl -X GET -H "Content-type: application/json"  http://<host>:8090/auth|
|/auth/login|Arbitrary login point that returns the name of current user|curl -X GET -H "Content-type: application/json"  http://<host>:8090/auth/login|
|/auth/logout|Delete session of current user|curl -X GET -H "Content-type: application/json"  http://<host>:8090/auth/logout|
|/auth/checkStatus|Check if backend is running|curl -X GET -H "Content-type: application/json"  http://<host>:8090/auth/checkStatus|