This set of examples show the capabilities of the ACT software in a scenario of Bioinformatics analysis.

Before you start any of these examples, you need to create or already have an account in the [Microsoft Azure Portal](https://portal.azure.com/). Then, log into the Portal and do the following steps:

* Create a Storage Account, your containers (input/output/scripts can be in the same container) and a SAS Token to access them.
* Create a Batch Account and link it to your Storage Account.
* Copy the configuration file from the example and fill it with your data, specifically **all batch and storage parameters**.
* Upload the example script and input blobs to the defined container and path, accordingly with what is in the configuration file.


### Examples:

* [ACT examples:](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Examples)
  * [Gene prediction with Prodigal](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Example_1)
  * [Splitting gene prediction files](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Example_2)
  * [Finding Antimicrobial resistance genes with HMMER](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Example_3)
  * [Simple Batch Example](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Example_Simple_Batch)