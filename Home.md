## **URL**

http://localhost:9000/authenticateUser

## **HEADER**

Content-Type application/json

## **METHOD**

POST

## **REQUEST PAYLOAD**

{
	"email": "ss@ss.com",
	"password": "qwer"
}


## **RESPONSE**

{
    "status": false,
    "code": 3,
    "desc": "User not registered"
}

{
    "status": true,
    "code": 2,
    "desc": "Incorrect password"
}


{
    "status": true,
    "code": 1,
    "desc": "User successfully logged in !!!"
}