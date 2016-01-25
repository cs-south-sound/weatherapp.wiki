# Overview
The wrapper object in weatherapp.js is 'wa'.  The object starts out empty and functionality will be added to it as objects with available properties and methods.

```javascript
    var wa = {};
    wa.myFunctionality = {//worthy properties and methods here
    };
```
Generic usage:

```javascript
    var result = wa.myFunctionality.method();
    var result = wa.myFunctionality.property;
```

## .convert usage
Convert weather related units of measure from one standard to another.

```javascript
    var farenheit = wa.convert.KtoF(k);
             -458 === wa.convert.KtoF(1);//expected

    var celsius   = wa.convert.KtoC(k);
    var farenheit = wa.convert.CtoF(c);
    var kelvin    = wa.convert.CtoK(c);
    var kelvin    = wa.convert.FtoK(f);
    var celsius   = wa.convert.FtoC(f);
```