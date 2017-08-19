Returns an array of objects representing all instruments in the project. The objects contain both the `instrument_name` and `instrument_label`.

There are no required/optional parameters for exporting Instruments.

### Return Value
* Returns an array of objects representing all instruments in the project.  

### Method Usage
```javascript
    redcap.instruments.export (function (err, res) {
      // error containts oprtional errors
      // res is return value
    });
```