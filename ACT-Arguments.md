This Section explains the arguments that can be used with the ACT program. All arguments are optional and if you don't provide some of them assume a default value, which is explained bellow.

Azure Custom Tasks - ACT v1.0

Usage: 
```bash
python3 azure_custom_tasks.py [-j JSON] [-i INPUT] [-xslcedrwfyvh] [-sI] [-sO] [-sS] [-sT] [-dI]
```

- **-h or --help** : Show the help message and exit.
- **-j or --json** : Use the specified JSON file as the configuration file. This file must be in the .json format and contain all the required configuration strings. If you don’t provide this parameter, the **default value** is to consider the existence of a file named **config.json** in the current working directory. If the JSON file doesn’t exist, the program finishes with an error message. **You cannot run ACT without a configuration file.** We explain this file and all its parameters in its [corresponding section](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Configuration-file) of this wiki.
- **-i or --input** : Use the strings in the INPUT file as inputs for the Tasks. It is expected that each line of this file contains one input description separated by comma, (1) the input string itself, (2) the input size, and (3) the required computing slots for this input, **only the first parameter is required, the other parameters are optional with default value 0 and 1 respectively**. We explain this in more detail in the [example 2](https://github.com/MeirellesLab/AzureCustomTasks/wiki/Examples#2-splitting-files).
- **-x or --exec** : Start the Batch Service, Pool, Job and Tasks, execution with the parameters specified in the configuration file. If you don't supply any argument **(other then -j and -i)** this is the **default behavior of ACT**.
- **-s or --show** : Show the debug information about the current execution: inputs, outputs, scripts and Tasks' commands.
- **-sI or --show-inputs** : Show the corresponding blobs from configured input.
- **-sO or --show-outputs** : Show the corresponding blobs from configured output.
- **-sS or --show-scripts** : Show the corresponding blobs from configured scripts.
- **-sT or --show-tasks** : Show the Tasks' commandLine for each Task.
- **-dI or --delete-inputs** : Delete the corresponding blobs from configured input.
- **-l or --list** : List Tasks by their states.
- **-c or --count** : Count Tasks by their states.
- **-d or --disable** : Disable the current Job and all associated Tasks, returning the Tasks that are running to the end of the execution queue. Cannot add new Tasks while the Job is disabled.
- **-e or --enable** : Enable the current Job and all associated Tasks, restarting the Task's allocation to the execution queue.
- **-r or --reactivate** : Reactivate all failed Tasks to requeue them.
- **-w or --wait** : Wait all Tasks to complete while showing the current progress.
- **-f or --free** : Terminate the batch and free its resources (deleting all Pools, Jobs and Tasks from the Batch Account).
- **-y or --yes** : Include this to --free command to confirm deletion without requiring user confirmation.
- **-v or --version** : Show ACT version number and exit.