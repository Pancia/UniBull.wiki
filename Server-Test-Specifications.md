### √ create a class ###
* with valid info
    * that does not exist
         * √ should return class info
         * √ and should add it to list of all classes
         * √ and should redirect to class page
    * that does exist
         * √ should return error
* with invalid info
    * √ should return an error

### √ getting all classes ###
* √ should return list of all classes

### √ joining an existing class ###
* that you are not enrolled in
    * √ should add to list of user's classes
    * √ and should redirect to that class page
* that you are already enrolled in
    * √ should return an error

### creating a thread in a class ###
* given that you are enrolled in it
    * with required info
        * √ should add the thread to the class threads
        * √ should return {action: "refresh"}
        * should add thread to user's submissions
    * without required info
        * √ should return an error
* given that you are not enrolled
    * √ should return an error

### √ viewing all threads in a class ###
* √ should return a list of all threads in class

### replying to a thread ###
* given that you are enrolled
    * with required info
        * √ should add reply to thread's replies
        * should return {action: "refresh"}
        * √ should add reply to user's submissions
    * without required info
        * should return an error
* given that you are not enrolled
    * should return an error

### replying to a reply ###
* given that you are enrolled
    * with required info
        * should add reply to reply's replies
        * should return {action: "refresh"}
        * should add reply to user's submissions
    * without required info
        * should return an error
* given that you are not enrolled
    * should return an error