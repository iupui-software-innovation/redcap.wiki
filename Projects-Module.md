# Work in progress
## Export Project Info
### Optional Parameters
This method does not require any parameters (you do still have to pass a params object at this time, however)  
Example:  
```javascript
projects.exportInfo({}, function(err, res) {
  if (err) {
    // handle error
    return;
  }
  console.log(res); // res is a hash containing project info
 }
```  

## Import Project Info
### Required Parameters
* ```data```: A hash of project attributes to be updated. Boolean attributes should have their value represented by 0 or 1. Attributes that can be updated are: project_title, project_language, purpose, purpose_other, project_notes, custom_record_label, secondary_unique_field, is_longitudinal, surveys_enabled, scheduling_enabled, record_autonumbering_enabled, randomization_enabled, project_irb_number, project_grant_number, project_pi_firstname, project_pi_lastname, display_today_now_button  
Example:  
```javascript
var params = {
  data: {
    project_title: 'My Project',
    surveys_enabled: 1
  }
};
projects.importInfo(params, function(err, res) {
  if (err) {
    //handle error
    return;
  }

  console.log(res); // prints 2
});
```