The idea is to have [environment agnostic code base](http://www.hacksparrow.com/running-express-js-in-production-mode.html) without any hard coded values. The behavior of the application will be determined by the values of the following environment variables.

* `NODE_ENV`  
 It needs to be `local` for the local environment. `production` for the production environment.
* `MY_SECRET`  
 It needs to be some arbitrary string that will be used for token generation.

You can set these variables in `.profile` by following [How do I set environment variables](http://askubuntu.com/questions/730/how-do-i-set-environment-variables/731#731). 

Once set, you can check it using REPL

![REPL](https://github.com/sridharrajs/ynbt/blob/master/imgs/environment-variables.png)

You can see the values of `NODE_ENV` & `MY_SECRET`.