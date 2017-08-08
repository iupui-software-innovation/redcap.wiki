## Export Project Info
### Method Usage
```javascript
projects.exportInfo({}, function(err, res) {
  if (err) {
    // handle error
    return;
  }
  console.log(res); // res is a hash containing project info
 }
```  

### Optional Parameters
This method does not require any parameters (you do still have to pass a params object at this time, however).
