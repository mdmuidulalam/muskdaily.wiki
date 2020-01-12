**1.** **_/account/signup_**

* **Job:** It will register new users if the post data provided properly.
* **Constraints:**
 1. One user can register once with an email address.
* **Method:** Post
* **Authentication:** Not needed
* **Post-Data Format:** `{
        FirstName string,
	LastName  string,
	Email     string,
	Password  string
}`
* **Status Code Description:**
 1. 201: Created a new account. (Not active yet, an activation email will be sent to the given email. Activation link will be valid for 5 minutes. And can be used once.)
 2. 409: Account was created before but not activated. (A new activation email will be sent to the given email. Activation link will be valid for 5 minutes. And can be used once.)
 3. 406: An account already exists with the given email.
 4. 400: The server cannot or will not process the request due to an apparent client error

