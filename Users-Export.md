## Export Users
Exports an array of objects representing the users participating in the creation of the project.

### Method Usage
```javascript
    redcap.users.export (null, function (err, res) {
      expect (err).to.be.null;
      expect (res).to.not.be.null;
      expect (res).to.be.an ('array').with.length (5);
      done ();
    });
```

Export has no optional/required parameters.
