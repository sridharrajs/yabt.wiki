## Developer Installation  
After [setting the necessary environment variable](https://github.com/sridharrajs/ynbt/wiki/How-to-setup-environment-variables), running a local instances involves two phase.

1. **Building the client**  
The entire client side is written using ES6, we need to transcompile it to ES5 for the browsers that don't support ES6 yet.  
``` gulp stream```  
This will watch the `client/` folder for changes and will transpile them into `dist/` as it happens.

2. **Starting the API server**  
Start the stateless API server  
```npm run dev```