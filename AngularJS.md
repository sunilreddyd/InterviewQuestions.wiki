<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
ng-app
ng-model
ng-bind
ng-init
ng-view //Routing
You can use "data-ng-", instead of "ng-", if you want to make your page HTML valid
{{ expression }}
The "ng-app" (module) directive defines the application, the "ng-controller" (controller) directive defines the controller
	<div ng-app="myApp" ng-controller="myCtrl">

	First Name: <input type="text" ng-model="firstName"><br>
	Last Name: <input type="text" ng-model="lastName"><br>
	<br>
	Full Name: {{firstName + " " + lastName}}

	</div>

	<script>
	var app = angular.module('myApp', []);
	app.controller('myCtrl', function($scope) {
		$scope.firstName= "John";
		$scope.lastName= "Doe";
	});
	</script>
AngularJS Objects
<div ng-app="" ng-init="person={firstName:'John',lastName:'Doe'}">
<p>The name is {{ person.lastName }}</p>
<p>The name is <span ng-bind="person.lastName"></span></p>

Modules and Controllers in Files
<script src="myApp.js"></script>
<script src="myCtrl.js"></script>


<li ng-repeat="x in names">

$rootScope and $scope

<select ng-model="selectedName" ng-options="x for x in names">
ng-options vs ng-repeat




