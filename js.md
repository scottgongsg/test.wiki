 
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

