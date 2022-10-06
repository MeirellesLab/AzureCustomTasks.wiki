This set of examples shows some capabilities of the ACT software.

## Common Setup

Before you start any of these examples, you need to create or already have an account in the [Microsoft Azure Portal](https://portal.azure.com/). Then, log into the Portal and do the following steps:

* [Create a Storage Account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create?tabs=azure-portal), [your containers](https://learn.microsoft.com/en-us/azure/storage/blobs/blob-containers-portal) (input/output/scripts can be in the same container) and a [SAS Token](https://improvado.io/docs/how-to-generate-an-azure-sas-token) to access them.
* [Create a Batch Account](https://learn.microsoft.com/en-us/azure/batch/batch-account-create-portal) and link it to your Storage Account.
* Copy the configuration file from the example and fill it with your data, specifically **the batch and storage credentials**.
  * The Base URL for Batch service is https://{account-name}.{region-id}.batch.azure.com
  * The Domain URL for Blob Storage is blob.core.windows.net
* [Upload the example script and input blobs](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal) to the defined container path, accordingly with what is in the configuration file.

***

* [ACT examples:](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Examples)
  * [Gene prediction with Prodigal](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Example-1)
  * [Splitting gene prediction files](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Example-2)
  * [Finding Antimicrobial resistance genes with HMMER](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Example-3)
  * [Simple Batch Example](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Example-Simple-Batch)