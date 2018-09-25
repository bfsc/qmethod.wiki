Go to firebase.com > create account/login > Add Project;  
After creating your project, to get the configuration, click on '</>' button or click on the gear then > Your apps > Add Firebase to  your web app > then copy everything that is inside var config = {... ;  

Open the file qmethod.js located at src folder, then find the line with var = config...

```js
var config = {
 
};
```

Then paste and it should be like this:

```js
var config = {
  apiKey: "your api key",
  authDomain: "your auth domain",
  databaseURL: "your db url",
  projectId: "your project id",
  storageBucket: "your store bucket",
  messagingSenderId: "your msg sender id"
};
```