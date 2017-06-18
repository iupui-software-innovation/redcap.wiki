Creating an instance of the redcap object:  
`var recap = require('redcap')(token, options);`  
Where token is the API token for your project, and options is a hash:  
    ```options.host```: the hostname of the redcap server (e.g. redcap.uits.iu.edu)  
    ```options.path```: the path to use for the redcap server (e.g. /api/)