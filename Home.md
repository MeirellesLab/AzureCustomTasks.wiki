# ACT - Azure Custom Tasks v.1.0

Welcome to the ACT wiki. Here you will find information to get you started executing Batch Tasks in the Microsoft Azure cloud environment using ACT.

* [What is ACT?](#about)
* [Installing ACT](#installation)
* [How Azure Batch Works?](How-Azure-Batch-Works%3F)
* [ACT usage arguments](ACT-Arguments)
* [ACT configuration file](Configuration-file)
* [ACT examples:](Examples)
  * [Gene prediction with Prodigal](Examples#1-prodigal)
  * [Splitting gene prediction files](Examples#2-split_files)
  * [Finding Antimicrobial resistance genes with HMMER](Examples#3-hmmer)


## About

ACT is a tool to execute custom tasks in the Microsoft Azure Batch Service, supporting the creation and execution of parallelized jobs.

This tool is perfect for promptly taking advantage of this batch cloud environment, allowing you to create multiple compute nodes with user-defined configurations for your application, speeding up the deployment and making the tasks less error prone, since it is highly reusable and minimizes the code that needs to be done to execute these tasks.

Using ACT is really straightforward, it is a single file application and to get you started you only need to follow the installation steps. Write your task scripts, copy one configuration file from the [examples](Examples) and change it to reflect your scenario. Place your scripts and inputs accordingly in the cloud storage and run the ACT command to start execution.

```bash
python3 azure_custom_tasks.py -j my_config.json -i my_inputs.csv
```

We invite you to read through this wiki to get more details about ACT usage and features. Also, feel free to [contact us](mailto:pablo.alessandro@gmail.com) if you still have any doubts or [create an issue here](/MeirellesLab/AzureCustomTasks/issues) if you run into any bugs.


## Installation

ACT was developed using Python 3 and runs from the command-line (i.e. terminal window in Linux or MacOSX, or at the DOS/PowerShell command-line in Windows). If you don't know if you have Python in your system, check out this [link](https://realpython.com/installing-python/). ACT requires Python v.3.6 or a later version.

Before you start, you have to download or clone our [repository](/MeirellesLab/AzureCustomTasks/) to you local machine.

To get access to the [Azure SDK for Python](/Azure/azure-sdk-for-python), you have to install some Azure libraries using the command:

```bash
pip3 install -r requirements.txt
```

or if you have Python3 set as default python command, use:

```bash
pip install -r requirements.txt
```

Then, you have to copy the azure_custom_task.py file from the [repository](https://github.com/MeirellesLab/AzureCustomTasks/tree/main/src/act) and place it in your working directory. Now you are ready to starting building your script and send it to run on the Microsoft Azure Batch. Check out our [examples](Examples) to get an overview of how to run your code.

Before start running your code we advise you to get to know the basics about [Microsoft Azure Batch Service](https://learn.microsoft.com/en-us/azure/batch/batch-technical-overview) to understand some terminology used here. We also explain the major points about [How Microsoft Azure Batch Works](https://github.com/MeirellesLab/AzureCustomTasks/wiki/How-Azure-Batch-Works%3F) here.
