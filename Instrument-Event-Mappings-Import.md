
## Import Instrument-Event Mappings
Allows the user to import an array of objects that represent the instrument-event mappings for the project. Returns the number of updated mappings.

### Method Usage
```javascript
      var params = {
        data: [
          {
            "arm_num": 1,
            "unique_event_name": "event_1_arm_1",
            "form": "test_followup_survey"
          }
        ]
      };

      redcap.instruments.importMappings (params, function (err, res) {
        expect (err).to.be.null;
        expect (res).to.equal (1);
        done ();
      });
```

### Required Parameters
* ```data```: The data for an arm you'd like to import. Check the "Import Instrument-Event Mappings" section of the REDCap API documentation for detailed info.