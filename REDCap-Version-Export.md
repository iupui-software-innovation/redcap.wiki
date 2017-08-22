Exports the current REDCap version as a string.

There are no required/optional parameters to get the REDCap Version.

### Return Value
* Returns the REDCap Version number.

### Method Usage
```javascript
    redcap.redcapVersion.export (function (error, res) {
      expect (error).to.be.null;
      expect (res).to.not.be.null;
      expect (res).to.be.a ('string');
      done ();
    });
```