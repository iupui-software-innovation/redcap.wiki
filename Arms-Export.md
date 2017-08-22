Exports all the arms for a given project unless given an array of arms to export.


### Optional Parameters
* ```arms```: An array of specific arms you wish to pull.

### Return Value
* Returns Arms for the project 

## Method Usage
```javascript
    var params = {
      arms: ['1']
    };

    redcap.arms.export (params, function (error, res) {
      // error containts oprtional errors
      if (err) {
          // handle error
      }
      else {
          // res is return value
          console.log (res);
      }
    });
```