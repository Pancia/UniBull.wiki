## Legend
P => POST, G => GET

`varID` => var identifier, currently just title or username

`$x` => get value of x

`:sym` => `{sym : $sym}`

## Endpoint list
```
User Stuff:
√   P - Authenticate 
        /user/login?:username&:password
        => userID
√   P - SignUp
        /user/signup?:username&:password&:email
        => userID
√   P - Log Out
        /user/:userID/logout
        => userID
√   P - Join Class
        /user/:userID/joinClass?:classID
        => {:redirect, :classes}
    G - Bookmarks
        /user/:userID/bookmarks?[:classID]
        => [#Bookmarks]
√   G - Public User Info
        /user/:userID
        => {:username, :email, :classes, :threads, :replies}

Thread:
√   G - All Threads
        /class/:classID/all
        => {:threads}
    G - Thread, default mode is preview
        /class/:classID/thread/:threadID?mode=(preview|expanded|full)
        => [(Preview
    P - Star Thread
        /class/:classID/thread/:threadID/star?:userID
        => ack
    P - Flag Thread
        /class/:classID/thread/:threadID/flag
        + {:msg, #TODO...}
        => ack
    G - Class Details
        /class/:classID/info
        => {:instructor, :TAs}
√   P - Create Thread
        /class/:classID/submit
        + {:title, :content}
        => {:threads, :action}
    G - Search Threads
        /class/:classID/search?#TODO...
        => [#Thread]
√   P - Edit Thread
        /class/:classID/thread/:threadID/edit
        + #Thread
        => {:thread}
√   P - Delete Thread
        /class/:classID/thread/:threadID/delete
        => ack

Classes:
√   G - Get all Classes
        /class/
        => {:classes}
    G - Search Classes
        /class/search?#TODO...
        => [#Class] #TODO maybe #MinClass
√   P - Create Class
        /class/create
        + {:title, :info, :school}
        => {:class, :redirect}

Reply:
    G - All Replies
        /class/:classID/thread/:threadID/all
        => {:replies}
    P - Star Reply
        /class/:classID/thread/:threadID/reply/:replyID/star?:userID
        => ack
    P - Flag Reply
        /class/:classID/thread/:threadID/reply/:replyID/flag
    G - Thread Info #TODO why is this necessary?
        /class/:classID/thread/:threadID
        => Thread
√   P - Reply To
        /class/:classID/thread/:threadID/reply
        /class/:classID/thread/:threadID/reply/:replyID/reply
        => {:replies, :action}
    P - Endorse
        /class/:classID/thread/:threadID/endorse?:userID
        /class/:classID/thread/:threadID/reply/:replyID/endorse?:userID
        => ack
√   P - Edit Reply
        /class/:classID/thread/:threadID/reply/:replyID/edit
        + #Reply
        => {:reply}
√   P - Delete Reply
        /class/:classID/thread/:threadID/reply/:replyID/delete
        => ack

Class Resources:
    G - Get All Resources
        /class/:classID/resources
        => [#Resources]
    P - Upload File
        /class/:classID/resources/upload?#TODO...
        + {#File}
        => ack
```
