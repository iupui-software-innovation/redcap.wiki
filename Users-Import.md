## Import Users
Allows you to add/remove users to/from your projects. Returns the number of users added/updated.

### Method Usage
```javascript
    var params = {
      data: []
    };

    redcap.users.import (params, function (err, res) {
      expect (err).to.be.null;
      expect (res).to.not.be.null;
      expect (res).to.be.a ('number');
      done ();
    });
```

### Required Parameters
* ```data```: The formatted data that will be imported. Check the API documentation for a full explanation of the formatting.