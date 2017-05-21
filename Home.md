{

<html lang="en" >
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <link rel="stylesheet" href="http://ajax.googleapis.com/ajax/libs/angular_material/1.1.0/angular-material.min.css">
  
<style>
.overlay {
    position: fixed; /* Sit on top of the page content */
    display: block; /* Hidden by default */
    width: 100%; /* Full width (cover the whole page) */
    height: 100%; /* Full height (cover the whole page) */
    top: 0; 
    left: 0;
    right: 0;
    bottom: 0;
    background-color: rgba(0,0,0,0.5); /* Black background with opacity */
    z-index: 2; /* Specify a stack order in case you're using a different order for other elements */
    cursor: pointer; /* Add a pointer on hover */
}

.innerItem {
   position: absolute;
   top: 50%;
   left: 50%;
}
</style>

</head>
<body >
  <!--
    Your HTML content here
  -->  
  
  <div ng-app="MyApp" ng-controller="AppCtrl">
  <md-content>
    <md-datepicker ng-model="myDate" md-placeholder="Enter date"></md-datepicker>
  </md-content>
  
  <input type="text" id="firstname">
  
  
  
<br>
  <md-button class="md-primary md-raised" ng-click="showAlert($event)">
      Alert Dialog
  </md-button>
  
  <br>
  <md-button class="md-primary md-raised" ng-click="showWait($event)">
      Show Wait
  </md-button>
  
  <div class="overlay" ng-click="noLoading()" ng-show="isLoading" ><md-progress-circular class="innerItem" md-mode="indeterminate" ng-click="noLoading()" ng-show="isLoading"></md-progress-circular></div>
  
</div>
  
  <!-- Angular Material requires Angular.js Libraries -->
  <script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular.min.js"></script>
  <script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular-animate.min.js"></script>
  <script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular-aria.min.js"></script>
  <script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular-messages.min.js"></script>

  <!-- Angular Material Library -->
  <script src="http://ajax.googleapis.com/ajax/libs/angular_material/1.1.0/angular-material.min.js"></script>
  
  <!-- Your application bootstrap  -->
  <script type="text/javascript">    
    /**
     * You must include the dependency on 'ngMaterial' 
     */


	 
angular.module('MyApp', ['ngMaterial', 'ngMessages']).controller('AppCtrl', function($scope,$mdDialog) {
  this.myDate = new Date();
  this.isOpen = false;
  
  
  
  $scope.showWait = function() {
	 $scope.isLoading = true;
   }
  
  $scope.noLoading = function() {
	 $scope.isLoading = false;
   }
  
  
  $mdDialog.hide();
  
  $scope.showAlert = function(ev) {
 
      alert = $mdDialog.alert({
        title: 'Attention',
        textContent: 'This is an example of how easy dialogs can be!',
        ok: 'Close'
      });

      $mdDialog
        .show( alert )
        .finally(function() {
          alert = undefined;
		  document.getElementById("firstname").focus();
		  
        });

	
	
  };

  
})
.config(function($mdDateLocaleProvider) {
    $mdDateLocaleProvider.formatDate = function(date) {
		
	if(date!=null){
	var day = date.getDate();
	if(day<10) day="0"+day;
    var monthIndex = date.getMonth()+1;
	if(monthIndex<10) monthIndex="0"+monthIndex;
    var year = date.getFullYear();

    return year+'-'+monthIndex+'-'+day;
      }else{
		return "";
	  }
    };
});


	
  </script>
  
</body>
</html>

}
