# Things to review

1. The HTTP requests (GET, POST, PATCH, DELETE)
2. The flow of Sinatra (Request -> Controller -> Query / Insert / Delete From Database -> Redirect or Render) IMPORTANT!!!!!
3. How do we get access to PATCH and DELETE Requests (Rack::MethodOverride)
4. How your database is setup (relationships between your models). Remember that the belongs_to always gets the foreign key.
5. How do params get their key and values.  (Keys are created from the input’s “name” attribute, ex: <input type=”text” name=”username”>. The values are assigned to that key based on what the user inputs.
6. Study on the authentication process. How Bcrypt is setup.
7. Password_digest instead of password
8. Has_secure_password
9. user.authenticate(password) comes from Bcrypt not ActiveRecord
10. Be able to explain sessions:
11. How sessions create cookies
12. Where the cookies are stored (in the browser)
13. What we use sessions for.

## SIDE NOTE: DONT FORGET SINATRA IS ALSO RUBY

# Examples of Code Challenges
* Search Feature
* Filter Buttons
* Alphabetizing (sorting using active record)

