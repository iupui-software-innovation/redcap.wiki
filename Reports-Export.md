This method allows you to export the dataset of a report created on a project's 'Data Exports, Reports, and Stats' page.

**Note about export rights**: Please be aware that Data Export user rights will be applied to this API request. For example, if you have 'No Access' data export rights in the project, then the API report export will fail and return an error. And if you have 'De-Identified' or 'Remove all tagged Identifier fields' data export rights, then some data fields *might* be removed and filtered out of the data set returned from the API. To make sure that no data is unnecessarily filtered out of your API request, you should have 'Full Data Set' export rights in the project.

Please note that all data export through this format will be in a flat format, not eav.

### Required Parameters
* ```report_id```: The report ID number located next to the report's name on the report list page of REDCap.

### Optional Parameters
* ```rawOrLabel```: Export the raw coded values or labels for the options of multiple-choice fields. This defaults to raw unless the label is specified.
* ```rawOrLabelHeaders```: Export the variable/field names (`raw`) or the field labels (`label`). This defaults to raw unless the label is specified.
* ```exportCheckboxLabel```: (Defaults to false unless true is given). Specifies the format of checkbox field values specifically when exporting the data as labels. When exporting labels, by default, all checkboxes will either have a value 'Checked' if they are checked or 'Unchecked' if not checked. But if this attribute is set to true, it will instead export the checkbox value as the checkbox option's label (e.g., 'Choice 1') if checked or it will be empty if not checked. If `rawOrLabel` is set to false, this value will be disregarded.

### Return Value
* Returns the project's data 

### Method Usage
```javascript
  var params = {
     report_id: 20785
  };

  redcap.reports.export (params, function (err, res) {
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