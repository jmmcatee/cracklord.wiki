For now, this page is going to be a place to store some ideas on a refactoring of how output is working.  Currently, we only support one type of output, which I am going to call the "table" type.  In the job struct returned from resouce servers to the queue, as well as the JSON objects used in the API, this is handled by two properties of the object: outputheaders and outputdata.  Headers is an array with the label for each column.  Data is a 2d array containing the results from our scripts / tools.  

This has worked for us thus far, but it has become apparent that we need a more flexible arrangement for output, as well as the ability to support multiple output methods (such as parsed NMap scan output, with the ability to download the entire XML file).  So, I'd like to remove outputheaders and outputdata job struct and replace them with simply "output."  Output will then be an array of outputs with the following type.  Tools can support 1 or more types of output by simple adding to this array: 

    type OutputData struct {
        Name string
        Type string
        Data string
        Download bool
        Display bool
    }

Name will be a tool defined string for the type that can be used to identify it for end users.  Type will be a simple string to allow whatever is consuming the API to know what to expect in the data.  Data will then be a JSON formatted string that is sent from the tool directly to the API in whatever format is to be expected.  Two booleans are also included, Download and Display.  If Display is set to true, then the API consumer should understand that the intent of the tool author was to have it displayed to the end user.  If download is set to true, then the intent was to provide the data to the user as a file.  These are not mutually exclusive and can be used together or not at all. 

## Output Types
### Table
The table output type uses a 2d array to send data to the user.  The assumption is that the first "row" of the array is the headers.  This will be displayed to the end user as a table presumably, and the download would be as a CSV. 

### Raw
The raw output type will take whatever data is in the string and print it directly to the screen if displayed.  If downloaded, it will also be provided raw.  This could be for original tool outputs, XML files, etc. 