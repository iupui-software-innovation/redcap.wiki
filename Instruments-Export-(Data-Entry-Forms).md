## Export Instruments (Data Entry Forms)
Returns an array of objects representing all instruments in the project. The objects contain both the `instrument_name` and `instrument_label`.

### Method Usage
```javascript
    redcap.instruments.export (null, function (err, res) {
      expect (err).to.be.null;
      expect (res).to.not.be.null;
      expect (res).to.be.an ('array');
      done ();
    });
```

There are no required/optional parameters for exporting Instruments.