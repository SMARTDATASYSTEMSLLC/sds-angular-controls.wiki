Currently we have 2 types of controls - our form-directives and our table-directives (grid) control.

Form-Directives
===============
The form controls provide a wrapper around form elements using bootstrap.   The main form control is the 'form-field' control.
By default the form-field control uses a 'stacked' layout.  You can also apply the 'horizontal' or 'grid'.
(The 'grid' layout is intended for use within the table-directives).

The form-field is the outer wrapper including the label and it handles display of validation.  

`<form-field></form-field>`

An 'empty' form-field will create by default a form-input control, for example, the above example is the same as if added like this:

`<form-field>
     <form-input></form-input>
</form-field>`

### Binding to the the form-field directive:
 
The form-field needs to exist within a form element.  The form-field expects a 'record' or a model object that is a part of the form.  It binds to this overall model object and then has a 'field' that binds to the property of the model.  A simple example of this can be found in the demo:

```javascript
vm.masterTestForm = {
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

    vm.testForm = angular.copy(vm.masterTestForm);
```