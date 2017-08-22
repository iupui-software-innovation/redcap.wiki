## Import Users
Allows you to add/remove users to/from your projects. Returns the number of users added/updated.

### Required Parameters
* ```data```: The formatted data that will be imported. Check the API documentation for a full explanation of the formatting.

### Method Usage
```javascript
    var params = {
      data: []
    };

    redcap.users.import (params, function (err, res) {
      // error containts oprtional errors
      // res is return value
    });
```