# Azure Batch Python Quickstart

This example is a port of the [Run a Batch Job](https://github.com/Azure-Samples/batch-python-quickstart) sample code, provided by Microsoft.

The major difference between this and the [Hello World Example](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Hello-World) is that now the input and scripts are placed in the storage container.

So, to start follow the [preparation steps](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Examples#common-setup).

Create the storage container (**_mydata_**) that will be used to inputs/script/output. 

[Upload the inputs and script files](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal). **You can't create an empty folder in a blob container, so don't forget to specify the folder when uploading each file**.