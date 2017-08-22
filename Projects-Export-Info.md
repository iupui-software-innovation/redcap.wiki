Allows you to export various attributes of a project. The following attributes will be returned:

### Optional Parameters
This method does not require any parameters.

### Return Value
* Returns the Attributes for the project. The format of the return is specified below.

```
project_id, project_title, creation_time, production_time, in_production, project_language, purpose, 
purpose_other, project_notes, custom_record_label, secondary_unique_field, is_longitudinal, surveys_enabled, 
scheduling_enabled, record_autonumbering_enabled, randomization_enabled, ddp_enabled, project_irb_number, 
project_grant_number, project_pi_firstname, project_pi_lastname, display_today_now_button
```
Boolean values will be represented by a 1 (true) or 0 (false) and dates/times will be in the format of Y-M-D H:M:S.

### Method Usage
```javascript
redcap.projects.export (function(err, res) {
      // error containts oprtional errors
      if (err) {
          // handle error
      }
      else {
          // res is return value
          console.log (res);
      }
}
```  