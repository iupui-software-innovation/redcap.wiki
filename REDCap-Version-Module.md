## Export REDCap Version
Exports the current REDCap version as a string.

### Method Usage
```javascript
    redcap.redcapVersion.export (null, function (error, res) {
      expect (error).to.be.null;
      expect (res).to.not.be.null;
      expect (res).to.be.a ('string');
      done ();
    });
```

Export has no optional/required parameters.