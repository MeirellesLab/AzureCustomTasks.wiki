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

Here, you can take a look at what is new in the config.json file content:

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
      "blobPrefix":"taskdata"
    },
...
```
The parameter **_tasks.inputs."areBlobsInInputStorage"_** is telling ACT to get its inputs from the configured input container, which here is **_mydata_** (**_storage.input."container":"mydata"_**) inside folder **_inputs/_** (**_storage.input."path":"inputs"_**), notice that due to the parameter storage.input."blobPrefix":"taskdata" only the files that start with the string **_taskdata_** will be selected as inputs.

The parameter **_tasks.inputs."inputFileExtension":".txt"_** defines the extension of the input files and **_tasks.inputs."outputFileExtension":"" define their expected output corresponding extension. The later, is required if you want to remove from the input list the inputs that already have their corresponding output in the storage. For this, you also need to put **_true_** in the parameter **_tasks.inputs."filterOutExistingBlobInOutputStorage"_**, but in this example, it is **_false_**.

The **_tasks.inputs."filterOutExistingTaskInCurrentJob": false_**, can be used to filter from the input list the inputs that already have a task associated with it. This is useful if a specific input caused an error and you want to place it to run again. In this case, you only need to set this parameter to **_true_**, erase the failed Task, and run the command again. This avoids the need to write a new job only to re-execute failed Tasks.

The parameters **_tasks.resources."automaticInputsUpload":true_** and **_tasks.resources."automaticScriptsUpload":true_** specifies that the input and script blobs must be copied to each Task, in their respective compute node. They will be placed in the current working directory of each Task and be executed from there.

Finally, the **_tasks."command"_** and **_tasks."commandSuffix"_** specifies the command that will be sent to each Task. Which for the first input is:

```bash
bash -c "./my_script.sh 'taskdata0.txt' "
```
After the execution check if the outputs for each Task placed in the logs, correspond to each input file.