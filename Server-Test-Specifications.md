### TODO: replying to a reply ###
* given that you are enrolled
    * with required info
        * should add reply to reply's replies
        * should return {action: "refresh"}
        * should add reply to user's submissions
    * without required info
        * should return an error
* given that you are not enrolled
    * should return an error

### Current Mocha Output ###
```
  testing class endpoints
    creating a class
      with valid info
        that does NOT already exist
          ✓ should return the class information
          ✓ should add it to the list of all classes
          ✓ should redirect to the new class page
        that already exists
          ✓ should return an error
          ✓ should redirect to the existing class
      with invalid info
        ✓ should return an error
    getting all the classes
      ✓ should return a list of all the classes
    joining an existing class
      that you are NOT enrolled in
        ✓ should redirect to the class page
        ✓ should add it to the users classes (294ms)
      that you ARE enrolled in
        ✓ should return an error (465ms)

  testing menu endpoints
    when getting the menu
      from nine for today
        - should contain a title, name, and meals

  testing reply endpoints
    replying to a thread
      given that you are enrolled in that thread's class
        with required info
          ✓ should add the reply to that thread's replies
          ✓ should add the reply to the user's replies

  testing thread endpoints
    creating a thread in a class
      that you are enrolled in
        with required info
          ✓ should add the thread to the class
          ✓ should return {action: 'refresh'}
          ✓ should add it to the user's threads
        without required info
          ✓ should return an error
      that you are NOT enrolled in
        ✓ should return an error
    viewing all threads in a class
      ✓ should return a list of all the threads in the class
    editing a thread in a class
      that you created
        should edit the content of the thread
    deleting a thread in a class
      that you created
        should remove the thread from the class

  testing user endpoints
    without authentication
      ✓ GET '/' should return a list of all users
      ✓ POST '/restricted' should be unauthorized
    logging in
      with invalid credentials
        ✓ (none) should return an error
        ✓ (only username) should return an error
        ✓ (both) should return an error (271ms)
      with valid credentials
        ✓ we are auth'd and redirected to '/home' (277ms)
        ✓ we can view restricted pages (274ms)
        ✓ we can access our *public* user info (276ms)
        ✓ we can't access other user's info
        for a long enough time
          ✓ we are denied access (278ms)
          but we've refreshed the token
            ✓ we are NOT denied access (277ms)
    after signing up
      with valid user info
        ✓ we are auth'd and redirected to /home (273ms)
        ✓ we are auth'd and redirected to '/home' (276ms)
        ✓ we can then login again successfully (545ms)
      when the username is already take
        ✓ should return an error (278ms)
```