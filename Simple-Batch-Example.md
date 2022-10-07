# Azure Batch Python Quickstart

This example is a port of the [Run a Batch Job](https://github.com/Azure-Samples/batch-python-quickstart) sample code, provided by Microsoft. To show how simple it is to create a new batch job using ACT.

The major difference between this and the [Hello World Example](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Hello-World) is that now we are simulating a real execution scenario where the inputs and scripts are placed in a storage container.

* To start, follow the [preparation steps](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Examples#common-setup).
* Then, [create the storage container](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-containers-portal) (**_mydata_**) that will be used to inputs/script/output.
* And, [upload the inputs and script files](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal). **You can't create an empty folder in a blob container, so don't forget to specify the folder when uploading each file**.

Then run ACT from the root folder using the command:
```bash
# To preview the execution before sending it to the cloud
python3 src/act/azure_custom_tasks.py -j examples/simplesbatch/config.json -s

# To run the command
python3 src/act/azure_custom_tasks.py -j examples/simplebatch/config.json
```

Here, you can take a look at what is new in config.json file content:

```json
...
"tasks": {
    "addCollectionStep":10,
    "inputs": {
      "areBlobsInInputStorage":true,
      "inputFileExtension":".txt",
      "outputFileExtension":"",
      "filterOutExistingBlobInOutputStorage": false,
      "filterOutExistingTaskInCurrentJob": false,
    },
    "resources": {
      "automaticInputsUpload":true,
      "automaticScriptsUpload":true
    },
    "logs": {
      "automaticUpload":true,
      "destinationPath":"logs/simplebatch/",
      "pattern":"../std*"
    },
    "outputs": {
      "automaticUpload":false
    },
    "command":"bash -c \"./my_script.sh ",
    "commandSuffix":"\"",
    "retryCount":0,
    "retentionTimeInMinutes":1000
  }
...
"storage": {
  ...
  "input": {
      "container":"mydata",
      "path":"inputs/",
      "blobPrefix":""
    },
...
```
The parameter **_tasks.inputs."areBlobsInInputStorage"_** is telling ACT to get its inputs from the configured input container which is mydata (**_storage.input."container":"mydata"_**) **_tasks.inputs."areBlobsInInputStorage"_** 
      "inputFileExtension":".txt",
      "outputFileExtension":"",
      "filterOutExistingBlobInOutputStorage": false,
      "filterOutExistingTaskInCurrentJob": false,


    "resources": {
      "automaticInputsUpload":true,
      "automaticScriptsUpload":true
    },