## Current User
When using Parse.com, all functions are are executed in the context of the 'Current User' (the user who made the request). On parse server there is no 'Current User' so every function is executed as a public function with no context of a user. 
It is important that you read the [no current user](https://github.com/ParsePlatform/parse-server/wiki/Compatibility-with-Hosted-Parse#no-current-user) section of the parse wiki so you know how to make calls using the a user's ```sessionToken```

## Before Save / After Save
Never save the object being saved in it's after save handler, no matter what.


## Master Key
[Master key must be passed explicitly](https://github.com/ParsePlatform/parse-server/wiki/Compatibility-with-Hosted-Parse#master-key-must-be-passed-explicitly)