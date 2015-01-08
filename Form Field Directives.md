The form controls provide a wrapper around form elements using bootstrap.   The main form control is the 'form-field' control.

Be sure to add sds-angular-controls to your app:
```
angular.module('myApp', [
    'ngSanitize',
    'ngMessages',
    'toggle-switch',
    'sds-angular-controls'
  ]);
``` 

By default the form-field control uses a 'stacked' layout.  You can also apply the 'horizontal' or 'grid'.
(The 'grid' layout is intended for use within the table-directives).  To use the 'horizontal' layout you can pass the 'horizontal' to the 'layout' property:

```html
<form-field layout='horizontal'></form-field>
```

The form-field is the outer wrapper including the label and it handles display of validation.  

```html
<form-field></form-field>
```

An 'empty' form-field will create by default a form-input control, for example, the above example is the same as if added like this:

```html
<form-field>
     <form-input></form-input>
</form-field>
```

### Binding to the the form-field directive:
 
The form-field needs to exist within a form element.  The form-field expects a 'record' or a model object that is a part of the form.  It binds to this overall model object and then has a 'field' that binds to the property of the model.  A simple example of this can be found in the demo:

```javascript
$scope.masterTestForm = {
      FirstName: "",
      LastName: "Gentile",
      Email: "",
      PhoneNumber: "",
      Age: 25,
      City: "",
      State: "",
      ZipCode: "",
      Price:  5.98,
      LikesIceCream: false,
      DateOfBirth : null,
      weight: 100,
      weightUnit: true
    };

    $scope.testForm = angular.copy(vm.masterTestForm);
```

The simplest binding example is to an input - in this case we will bind to the 'FirstName' property as follows:

```html
<form name="testFrm" novalidate>
   <form-field record="testForm" field="FirstName"></form-field>
</form>
```

A better example would be to include a label and to require this field:

```html
<form name="testFrm" novalidate>
   <form-field record="testForm" field="FirstName" label="First Name" is-required="true"></form-field>
</form>
```


