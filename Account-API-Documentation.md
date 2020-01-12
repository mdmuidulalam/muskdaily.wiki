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
 1. 201: Created a new account. (Not active yet, an activation email will be sent to the given email.)
 2. 409: Account was created before but not activated. (A new activation email will be sent to the given email.)
 3. 406: An account already exists with the given email.
 4. 400: The server cannot or will not process the request due to an apparent client error

**2.** **_/account/activate_**

* **Job:** It will activate the account if proper code is provided. The code will be sent to user through email.
* **Constraints:**
 1. The code can be used once.
* **Method:** Post
* **Authentication:** Not needed
* **Post-Data Format:** `{
        Email          string,
	ActivationCode string
}`
* **Status Code Description:**
 1. 200: The account is activated.
 2. 401: Wrong activation code is given.
 3. 409: The account is already activated.
 4. 406: The account is not registered yet.
 5. 400: The server cannot or will not process the request due to an apparent client error



