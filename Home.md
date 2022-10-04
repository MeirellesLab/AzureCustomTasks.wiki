# ACT - Azure Custom Tasks v.1.0

Welcome to the ACT wiki. Here, you will find information about how to start executing Batch Tasks in the Microsoft Azure cloud environment using ACT.

* [What is ACT?](#about)
* [Installing ACT](#installation)
* [How Azure Batch Works?](How-Azure-Batch-Works%3F)
* [ACT usage](ACT-Usage)
  * [What ACT Does and Doesn't do](ACT-Usage#what-act-does-and-doesnt-do)
  * [ACT Arguments](ACT-Usage#act-arguments)
* [ACT configuration file](Configuration-file)
* [ACT examples:](Examples)
  * [Gene prediction with Prodigal](Example-1)
  * [Splitting gene prediction files](Example-2)
  * [Finding Antimicrobial resistance genes with HMMER](Example-3)
  * [Simple Batch Example](Example-Simple-Batch)


## About

ACT is a tool to execute customized tasks in the Microsoft Azure Batch cloud service, supporting the creation and execution of parallelized jobs.

This tool is perfect for promptly taking advantage of this batch cloud environment, allowing you to create multiple compute nodes with user-defined configurations for your application, speeding up the deployment and making the tasks less error prone, since it is highly reusable and minimizes the code that needs to be done to execute these tasks.

Using ACT is really straightforward and to get started, you only need to:
* Follow the [installation steps](#installation);
* Write your task scripts;
* Copy a configuration file from one of our [examples](Examples) and change it to reflect your scenario;
* Place your scripts and inputs in the cloud storage;
* Run the ACT command to start execution:

```bash
python3 azure_custom_tasks.py -j my_config.json -i my_inputs.csv
```

We invite you to read through this wiki to get more details about ACT usage and features. Also, feel free to [contact us](mailto:pablo.alessandro@gmail.com) if you still have any doubts or [create an issue here](/MeirellesLab/AzureCustomTasks/issues) if you run into any bugs.

If you are new to cloud programming, we advise you to get to know the basics about [Microsoft Azure Batch Service](https://learn.microsoft.com/en-us/azure/batch/batch-technical-overview) to understand some terminology used here. We explain the major points about [How Microsoft Azure Batch Works](How-Azure-Batch-Works%3F) here. Also, check out and try to follow the [Azure Batch best practices](https://learn.microsoft.com/en-us/azure/batch/best-practices?source=recommendations) when using ACT.

## Installation

ACT was developed using Python 3 and runs from the command-line (i.e. terminal window in Linux or Mac OSX, or at the DOS/PowerShell command-line in Windows). If you do not know if you have Python in your system, check out this [link](https://realpython.com/installing-python/). ACT requires Python v.3.6 or a later version.

Before you start, you have to download or clone our [repository](/MeirellesLab/AzureCustomTasks/) to your local machine.

Also, to get access to the [Azure SDK for Python](/Azure/azure-sdk-for-python), you have to install some Azure libraries, using the _requirements.txt_ file from our root directory and the following command:

```bash
pip3 install -r requirements.txt
```

ACT is a single file application, it's placed in the directory _/src/act_. Copy it from there to your working directory.

Now, you are ready to start building your scripts and run them on the cloud. 

Check out our [examples](Examples) to get an overview of how to run your code.