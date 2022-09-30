Azure Batch runs large-scale applications efficiently in the cloud. Schedule compute-intensive tasks and dynamically adjust resources for your solution without managing infrastructure.

Azure Batch creates and manages a pool of compute nodes (virtual machines), installs the applications you want to run, and schedules jobs to run on the nodes. There's no cluster or job scheduler software to install, manage, or scale. Instead, you use [Batch APIs and tools](https://learn.microsoft.com/en-us/azure/batch/batch-apis-tools), command-line scripts, or the Azure portal to configure, manage, and monitor your jobs.

There is no additional charge for using Batch. You only pay for the underlying resources consumed, such as the virtual machines, storage, and networking.

Batch works well with intrinsically parallel (also known as "embarrassingly parallel") workloads. These workloads have applications which can run independently, with each instance completing part of the work. When the applications are executing, they might access some common data, but they don't communicate with other instances of the application. Intrinsically parallel workloads can therefore run at a large scale, determined by the amount of compute resources available to run applications simultaneously.

# Basic Workflow

The following high-level workflow is typical of nearly all applications and services that use the Batch service for processing parallel workloads:

1. Upload the data files that you want to process to an [Azure Storage](https://learn.microsoft.com/en-us/azure/storage/) account. Batch includes built-in support for accessing Azure Blob storage, and your tasks can download these files to [compute nodes](https://learn.microsoft.com/en-us/azure/batch/nodes-and-pools#nodes) when the tasks are run.
2. Upload the application files that your tasks will run. These files can be binaries or scripts and their dependencies, and are executed by the tasks in your jobs. Your tasks can download these files from your Storage account, or you can use the [application packages](https://learn.microsoft.com/en-us/azure/batch/nodes-and-pools#application-packages) feature of Batch for application management and deployment.
3. Create a [pool](https://learn.microsoft.com/en-us/azure/batch/nodes-and-pools#pools) of compute nodes. When you create a pool, you specify the number of compute nodes for the pool, their size, and the operating system. When each task in your job runs, it's assigned to execute on one of the nodes in your pool.
4. Create a [job](https://learn.microsoft.com/en-us/azure/batch/jobs-and-tasks#jobs). A job manages a collection of tasks. You associate each job to a specific pool where that job's tasks will run.
5. Add [tasks](https://learn.microsoft.com/en-us/azure/batch/jobs-and-tasks#tasks) to the job. Each task runs the application or script that you uploaded to process the data files it downloads from your Storage account. As each task completes, it can upload its output to Azure Storage.
6. Monitor job progress and retrieve the task output from Azure Storage.

***

![Microsoft Azure Batch Workflow](https://learn.microsoft.com/en-us/azure/batch/media/batch-technical-overview/tech_overview_03.png)

***

**Source: All information here comes from [Microsoft Azure Batch documentation](https://learn.microsoft.com/en-us/azure/batch/). For more details you can check it out directly.**