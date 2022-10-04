# Hello World Example

ACT's Hello World contains two files, the config.json and the inputs.csv

This config file has the minimal parameters required to run ACT. Most features are set to **_"include":false_** meaning that it will not be used. It will create a pool with only one VM node (**_"lowPriorityNodeCount":1_**) of the smaller type (**_"vmSize":"Standard_A1_v2"_**), that can execute up to 2 task slots at once (**_"taskSlotsPerNode":2_**), using the Ubuntu server 20.04 image ("**_vmConfiguration_**"). 

The inputs are set to not come from storage (**_inputs."areBlobsInInputStorage":false_**), so it needs to receive an input file on execution. 

The output will be placed on the log files (stdout.log and stderr.log from logs."pattern":"../std*"), that will be automatically uploaded (logs."automaticUpload":true) to the output container (storage.output."container":"mydata") at folder '/logs/helloworld/' (logs."destinationPath":"logs/helloworld/").

Before run it, you only need to setup the config credentials and create the output container (**_mydata_**) and from the AzureCustomTask root folder use the command:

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
    "dedicatedNodeCount":0,
    "lowPriorityNodeCount":1,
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
      "areBlobsInInputStorage":false,
      "filterOutExistingTaskInCurrentJob": false,
      "taskSlotFormula": [ ]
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
    "command":"echo 'Hello world from the ACT Hello world sample!' && echo ",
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

And the input.csv:

```csv
HELLO_WORLD_1
HELLO_WORLD_2
HELLO_WORLD_3
```

Expected Output, from each stdout.log file will be:

> Hello world from the ACT Hello world sample! on HELLO_WORLD_1

> Hello world from the ACT Hello world sample! on HELLO_WORLD_2

> Hello world from the ACT Hello world sample! on HELLO_WORLD_3