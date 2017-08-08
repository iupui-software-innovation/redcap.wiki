## Generate Next Record Name Test
### Method Usage
```javascript
projects.generateModule({}, function(err, res) {
      expect (err).to.be.null;
      expect (res).to.not.be.empty;
      expect (res.project_title).to.equal ('REDCap.js (Test)');
      done ();
 }
```  

### Optional Parameters
This method does not require any parameters (you do still have to pass a params object at this time, however).
