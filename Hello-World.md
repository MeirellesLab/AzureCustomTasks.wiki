# Hello World Example

ACT's Hello World contains two files, the config.json and the inputs.csv. In the following lines we will explain in more details the execution of this example and the contents of each of these files.

Before run this example, you must [setup the config credentials](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Examples#common-setup) and create the storage output container (**_mydata_**).

Then, from the AzureCustomTask root folder use the command:

```bash
# To preview the execution before send to cloud
python3 src/act/azure_custom_tasks.py -j examples/helloworld/config.json -i examples/helloworld/inputs.csv -s

# To run the command
python3 src/act/azure_custom_tasks.py -j examples/helloworld/config.json -i examples/helloworld/inputs.csv
```

Here, you can take a look in the entire config.json file content:

```json
{
  "batch": {
    "accountName":"PLACE_YOUR_BATCH_ACCOUNT_NAME_HERE",
    "accountKey":"PLACE_YOUR_BATCH_ACCOUNT_KEY_HERE",
    "accountUrl":"PLACE_YOUR_BATCH_ACCOUNT_URL_HERE"
  },
  "pool": {
    "id":"PoolHelloWorld",
    "dedicatedNodeCount":1,
    "lowPriorityNodeCount":0,
    "taskSlotsPerNode":2,
    "vmSize":"Standard_A1_v2",
    "vmConfiguration": {
        "imageReference": {
            "publisher": "canonical",
            "offer": "0001-com-ubuntu-server-focal",
            "sku": "20_04-lts",
            "version": "latest"
        },
        "nodeAgentSKUId": "batch.node.ubuntu 20.04"
    },
    "useEphemeralOSDisk":false,
    "nodeStorageContainers": {
      "mount":false
    },
    "nodeAutoScale": {
      "include":false
    },
    "applications": {
      "include":false
    },
    "startupTask": {
      "include":false
    }
  },
  "job": {
    "id":"MyJobHelloWorld"
  },
  "tasks": {
    "addCollectionStep":10,
    "inputs": {
      "areBlobsInInputStorage":false
    },
    "resources": {
      "automaticInputsUpload":false,
      "automaticScriptsUpload":false
    },
    "logs": {
      "automaticUpload":true,
      "destinationPath":"logs/helloworld/",
      "pattern":"../std*"
    },
    "outputs": {
      "automaticUpload":false
    },
    "command":"bash -c \"echo -n 'Hello world from the ACT Hello world example! on ' && echo ",
    "commandSuffix":"\"",
    "retryCount":0,
    "retentionTimeInMinutes":1000
  },
  "storage": {
    "accountName":"PLACE_YOUR_STORAGE_ACCOUNT_NAME_HERE",
    "accountDomain":"PLACE_YOUR_STORAGE_ACCOUNT_DOMAIN_HERE",
    "accountSASToken":"PLACE_YOUR_STORAGE_SAS_TOKEN_HERE",
    "scripts": {
      "container":"mydata",
      "blobPrefix":"scripts/"
    },
    "input": {
      "container":"mydata",
      "path":"inputs/",
      "blobPrefix":""
    },
    "output": {
      "container":"mydata",
      "path":"output/",
      "blobPrefix":""
    }
  },
  "cleanup": {
    "timeoutInMinutes":10
  }
}
```

This config file has the minimal parameters required to run ACT. Most features are set to **_false_** meaning that it will not be used. 

Here, we create a pool with only one VM node (**_pool."lowPriorityNodeCount":1_**) of the smaller type (**_pool."vmSize":"Standard_A1_v2"_**), that can execute up to 2 task slots at once (**_pool."taskSlotsPerNode":2_**), using the Ubuntu server 20.04 image (**_pool."vmConfiguration"_**). 

The inputs are set to not come from storage (**_tasks.inputs."areBlobsInInputStorage":false_**), so it needs to receive an input file on execution. 

In this examples the contents of the inputs.csv is:

```csv
HELLO WORLD 1
HELLO WORLD 2
HELLO WORLD 3
```

For each Task, ACT always execute the command from the parameter **_tasks."command"_** appended with its received input, enclosed in single quotes followed by an unmatched double quote. **OBS: When using ACT, always leave an open double quote in the _tasks.command_ parameter to close the unmatched final double quote added after the input string**. You can find some guidance to create your command in the [recommended practices to wrap Linux commands in Azure Batch](https://github.com/Azure-Samples/azure-batch-samples/tree/master/Python/Batch#azure-batch-on-linux-best-practices). So, here for the first input, the Task command will be:

```bash
bash -c "echo 'Hello world from the ACT Hello world sample!' && echo 'HELLO WORLD 1'"
```

The output will be placed in the log files (stdout.log and stderr.log from **_tasks.logs."pattern":"../std\*"_**), that will be automatically uploaded (**_tasks.logs."automaticUpload":true_**) to the output container (**_storage.output."container":"mydata"_**) at folder '/logs/helloworld/' (**_tasks.logs."destinationPath":"logs/helloworld/"_**).

The content of the expected output, from each stdout.log file will be:

> Hello world from the ACT Hello world sample! on HELLO WORLD 1

> Hello world from the ACT Hello world sample! on HELLO WORLD 2

> Hello world from the ACT Hello world sample! on HELLO WORLD 3