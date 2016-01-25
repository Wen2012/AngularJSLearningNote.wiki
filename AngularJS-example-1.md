Welcome to the AngularJSLearningNote wiki!

Example 1
<!doctype html>
<html ng-app>
   
   <head>
      <script src = "https://ajax.googleapis.com/ajax/libs/angularjs/1.3.3/angular.min.js"></script>
   </head>
   
   <body>
      <div>
         <label>姓名:</label>
         <input type = "text" ng-model = "name" placeholder = "您的名字">
         <hr />
         
         <h1>您好 {{name}}!</h1>
      </div>
      
   </body>
</html>