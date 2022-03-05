## Instructor Registration
### Endpoint
`"http://localhost:8080" + "/instructor/register"`
### Request
Method: `POST`

Fields:
| Elements | Type | Required |
| -------- | ---- | -------- |
| Email | Text | True |
| Password | Text | True |

Example:
```
{
    "email": "abc@xyz.com",
    "password": "12345678"
}
```
Response:
Possible status: `200`, `400`, `500`

## Instructor Login
### Endpoint
`"http://localhost:8080" + "/instructor/login"`
### Request
Method: `POST`

Fields:
| Elements | Type | Required |
| -------- | ---- | -------- |
| Email | Text | True |
| Password | Text | True |

Example:
```
{
    "email": "abc@xyz.com",
    "password": "12345678"
}
```
Response:
Possible status: `200`, `400`, `500`

## Student Registration
### Endpoint
`"http://localhost:8080" + "/student/register"`
### Request
Method: `POST`

Fields:
| Elements | Type | Required |
| -------- | ---- | -------- |
| Email | Text | True |
| Password | Text | True |

Example:
```
{
    "email": "abc@xyz.com",
    "password": "12345678"
}
```
Response:
Possible status: `200`, `400`, `500`

## Student Login
### Endpoint
`"http://localhost:8080" + "/student/login"`
### Request
Method: `POST`

Fields:
| Elements | Type | Required |
| -------- | ---- | -------- |
| Email | Text | True |
| Password | Text | True |

Example:
```
{
    "email": "abc@xyz.com",
    "password": "12345678"
}
```
Response:
Possible status: `200`, `400`, `500`