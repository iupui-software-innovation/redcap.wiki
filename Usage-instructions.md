## redcap.js initialization
`var redcap = require('redcap.js')(token, options);`  

Where `token` is the API token for your project, and `options` is a hash containing the following two values:  
    ```options.host```: the hostname of the redcap server (e.g. redcap.uits.iu.edu)  
    ```options.path```: the path to use for the redcap server (e.g. /api/)

## Accessing a method in a given module
`redcap.<module name>.<method name> (params, callback);`

Where `params` is an object containing all required parameters for the method and optional parameters you'd like to include. Please check the individual module pages for the names of all parameters for each method.

