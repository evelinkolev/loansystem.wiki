## Authentication

### Register

```js
POST {{host}}api/authentication/register
```

#### Register Request

```json
{
	"firstName": "Test",
	"lastName": "Testov",
	"email": "testtestov@example.com",
	"password": "Passw0rd!"
}
```

#### Register Response

```js
200 OK
```

```json
{
	"token":"eyJh...Qebeu-Hwvk5622"
}
```

### Login

```js
POST {{host}}api/authentication/login
```

#### Login Request

```json
{
	"email": "testtestov@example.com",
	"password": "Passw0rd!",
}
```

#### Login Response

```js
200 OK
```

```json
{
	"token":"eyJh...Qebeu-Hwvk5622"
}
```

## JoinAndBorrow

### Members

```js
POST {{host}}api/join-and-borrow
```

#### Join and Borrow Post Request

```json
{
	"purchasePrice": 400000,
        "downPayment": 80000,
	"loanTermYears": 30,
        "interestRate": 5,
        "repaymentDate": "2023-07-18T09:41:57.843Z"
}
```

#### Join and Borrow Post Response

```js
200 OK
```

```json
{
        "id": "9651ad1d-bb64-4872-ba61-08db85d82f7f",
	"purchasePrice": 400000,
        "downPayment": 80000,
	"loanTermYears": 30,
        "interestRate": 5,
        "repaymentDate": "2023-07-18T09:41:57.843Z",
	"userId": "0fe4f18d-7784-4e1f-973b-5743cgc7dca",
        "status": 0
}
```

```js
GET {{host}}api/join-and-borrow/{loanId}
```

#### Join and Borrow Get Request

```json
{
	"loanId": "9651ad1d-bb64-4872-ba61-08db85d82f7f"
}
```

#### Join and Borrow Get Response

```js
200 OK
```

```json
{
        "id": "9651ad1d-bb64-4872-ba61-08db85d82f7f",
	"purchasePrice": 400000,
        "downPayment": 80000,
	"loanTermYears": 30,
        "interestRate": 5,
        "repaymentDate": "2023-07-18T09:41:57.843Z",
	"userId": "0fe4f18d-7784-4e1f-973b-5743cgc7dca",
        "status": 0
}
```

```js
PUT {{host}}api/join-and-borrow/{loanId}
```

#### Join and Borrow Put Request

```json
{
	"loanId": "9651ad1d-bb64-4872-ba61-08db85d82f7f"
}
```

#### Join and Borrow Put Response

```js
403 FORBIDDEN
```

_Member cannot access the application for other members._

```js
GET {{host}}api/join-and-borrow/{loanId}
```

#### Join and Borrow Get Request

```json
{
	"loanId": "0001ad1d-0000-0000-ba61-08db85d82f7f"
}
```

#### Join and Borrow Get Response

```js
403 FORBIDDEN
```

```js
DELETE {{host}}api/join-and-borrow/{loanId}
```

#### Join and Borrow Delete Request

```json
{
	"loanId": "9651ad1d-bb64-4872-ba61-08db85d82f7f"
}
```

#### Join and Borrow Delete Response

```js
403 FORBIDDEN
```

### Agents

```js
GET {{host}}api/join-and-borrow/{loanId}
```

#### Join and Borrow Get Request

```json
{
	"loanId": "0001ad1d-0000-0000-ba61-08db85d82f7f"
}
```

#### Join and Borrow Get Response

```js
200 OK
```

```json
{
        "id": "0001ad1d-0000-0000-ba61-08db85d82f7f",
	"purchasePrice": 800000,
        "downPayment": 160000,
	"loanTermYears": 30,
        "interestRate": 5,
        "repaymentDate": "2022-05-1T011:03:57.843Z",
	"userId": "00000000-7784-0000-973b-5743cgc7dca",
        "status": 0
}
```

```js
PUT {{host}}api/join-and-borrow/{loanId}
```

#### Join and Borrow Put Request

```json
{
	"loanId": "0001ad1d-0000-0000-ba61-08db85d82f7f"
}
```

#### Join and Borrow Put Response

```js
200 OK
```

```json
{
        "id": "0001ad1d-0000-0000-ba61-08db85d82f7f",
	"purchasePrice": 800000,
        "downPayment": 160000,
	"loanTermYears": 30,
        "interestRate": 5,
        "repaymentDate": "2022-05-1T011:03:57.843Z",
	"userId": "00000000-7784-0000-973b-5743cgc7dca",
        "status": 2
}
```

```js
DELETE {{host}}api/join-and-borrow/{loanId}
```

#### Join and Borrow Delete Request

```json
{
	"loanId": "0001ad1d-0000-0000-ba61-08db85d82f7f"
}
```

#### Join and Borrow Delete Response

```js
403 FORBIDDEN
```

### Administrators

```js
DELETE {{host}}api/join-and-borrow/{loanId}
```

#### Join and Borrow Delete Request

```json
{
	"loanId": "9651ad1d-bb64-4872-ba61-08db85d82f7f"
}
```

#### Join and Borrow Delete Response

```js
204 NO CONTENT
```