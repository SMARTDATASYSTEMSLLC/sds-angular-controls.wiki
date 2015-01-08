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

Currently the Form-Field directive supports the following options:
* record (two-way binding)
* field (one-way binding)
* isRequired
* isReadonly
* label
* rowClass
* layout (stacked by default, 'horizontal', 'grid')
* labelCss
* layoutCss
* showLabel (default: true)
* errorLayoutCss
* hideValidationMessage (default: false)
* validationFieldName

### Field types

Field types represent the control to be used inside the form-field, for example, an input, textarea, select/options, etc...  They are all used as followed:
```html
<form-field record="myModel" field="stateCode">
   <form-select items="states"></form-select>
</form-field>
```

We currently support the following field types:
---
form-input:
```html
<form-input>
```
    options: log (boolean), placeholder (string), mask (string), style (string) , max (number), min  
    (number), type (text, email, number etc.. see the InputTypes), layoutCss, inputLayout, rightLabel,
    isReadonly (boolean)
---
form-select:
```html
<form-select>
<form-select items='states'>  
<form-select items='states' itemKey='stateCode' itemValue='state'>
```
    options: items, itemKey, itemValue, log(boolean), style, layoutCss, isReadonly (boolean)
---
form-text-area:
```html
<form-text-area>
```
    options: log(boolean), style, layoutCss, isReadonly (boolean)
---
form-date-picker:
```html
<form-date-picker>
<form-date-picker disableTimepicker='true'>
```
    options: dateFormat, log, style, layoutCss, isReadonly (boolean), disableTimepicker (boolean)
---
form-time-picker:
```html
<form-time-picker>
```
    options: layoutCss, isReadonly (boolean)
---
form-toggle:
```html
<form-toggle>
<form-toggle toggleSwitchType='inverse' onLabel='Yes' offLabel='No'>
```
    options: log (boolean), toggleField, toggleSwitchType, onLabel
    offLabel, style, type, layoutCss, isReadonly (boolean)
---
form-text-toggle:
```html
<form-text-toggle>
```
    options: (see form-toggle)
---
form-numeric-input (used for monetary)
```html
<form-numeric-input>
```
    options: log (boolean), placeholder, style, layoutCss
    rightLabel, isReadonly (boolean)
---

Examples (see demo)
```html
<h3>Stacked Form</h3>
      <form name="testFrm" ng-submit="vm.save(testFrm)" novalidate>
          <form-field record="vm.testForm" field="FirstName" label="First Name" is-required="true">
          </form-field>
          <form-field record="vm.testForm" field="LastName" is-required="true">
              <form-input type="text" log="true" is-readonly="true"></form-input>
          </form-field>
          <form-field record="vm.testForm" field="PhoneNumber" is-required="true" layout-css="col-md-2">
              <form-input type="tel" log="true" mask="(999)-999-9999"></form-input>
          </form-field>
          <form-field record="vm.testForm" field="Price" is-required="true" validation-field-name="The price">
              <form-numeric-input></form-numeric-input>
          </form-field>
          <form-field record="vm.testForm" field="Email" is-required="true" layout-css="col-md-8">
              <form-input type="email"></form-input>
          </form-field>
          <form-field label="Weight" record="vm.testForm" field="weight">
              <form-text-toggle on-label="kg" off-label="lb" toggle-field="weightUnit" toggle-switch-type="inverse"></form-text-toggle>
          </form-field>
          <form-field record="vm.testForm" field="Age" is-required="true" layout-css="col-md-2">
              <form-input log="true" type="number" min="1" max="110"></form-input>
          </form-field>
          <form-field record="vm.testForm" field="State" label="State" is-required=true>
              <form-select items="vm.states" log="true" item-key="stateCode" item-value="stateName"></form-select>
          </form-field>
          <form-field label="DOB" disable-timepicker="true" placeholder="Select Date" record="vm.testForm" field="DateOfBirth">
              <form-date-picker></form-date-picker>
          </form-field>

          <form-field label="Do you like ice cream?" record="vm.testForm" field="LikesIceCream">
              <form-toggle log="true" on-label="Yes" off-label="No"></form-toggle>
          </form-field>

          <input type="submit" value="Submit" class="btn btn-primary" ng-disabled="testFrm.$invalid">
      </form>
```
