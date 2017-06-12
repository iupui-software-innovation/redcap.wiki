# Utilities
The utils module contains some useful functions for use inside the redcap.js module.  
Usage: `const utils = require('<path to /lib>/utils')(apiData);` where apiData is an object containing host, token, and path keys for the project.
* utils#post:
  Sends a post HTTP request.  
  Usage: `utils.post(data, callback);` where data is an object containing all parameters to be sent in the post (other than the API token) and callback is a callback function with the signature `function(err, res)`. If there is any error, the err object will contain the property `error`, with an error message, and res should be empty. Otherwise, res will contain the response from the redcap server and err will be empty.
* utils#keyCheck:
  Handles the required and optional parameters for a REDCap API request.  
  Usage: `var keys = utils.keyCheck(params, keySet);` where params are the parameters being checked for keys, and keySet is an object containing the properties `required` and/or `optional`, which are both arrays of strings. The function returns an object with the properties `valid, errmsg, keys`. If valid is false, the error that occured will be described in errmsg, otherwise the compiled set of keys will be in keys. If neither property of keySet is defined, or if required is defined and any required keys are missing from params, it will produce an error. Extraneous keys in params will be ignored.