




# CBC Binary Toolkit User's Guide

This guide is for those who want to get up and running with the built-in functionality provided with the toolkit. This includes how to use the example YARA Analysis Engine, as well as details of the built-in SQLite State Management database, and other components.

# How to use the out of the box functionality of the Binary Analysis Toolkit 

## Assumptions  
These are the assumptions we make when using this system OOB
1. The Toolkit has been installed via pip

`pip install cbc-binary-toolkit` 

2. Assumption 2

## Components Included Out of the Box
The toolkit can be run with minimal configuration out of the box. We've included an example **Analysis Utility** that uses a **Built-in State Management Database** and **YARA Analysis Engine** to show what is possible. 


### Analysis Utility
The analysis utility is your entry point to the toolkit. Through command line arguments, you can `analyze` hashes, `clear` hashes that have already been analyzed from the state management database, or `restart` analyzing hashes if an error occurs during runtime and some hashes aren't fully analyzed.

See the [`How to use Out of the Box Functionality`](https://github.com/carbonblack/cbc-binary-toolkit/wiki/UserGuide#how-to-use-out-of-the-box-functionality) section below for instructions.


#### How the Analysis Utility example steps through execution
The example analysis utility
1. Loads your configuration file (put link to configuring the file)
2. Initializes the necessary components (put link to components/ maybe diagram), then
3. Executes your desired functionality: `analyze`, `clear`, or `restart`.  

If you choose to `analyze` hashes, the toolkit then 

4. Communicates with the Unified Binary Store (UBS)
5. Gives the metadata retrieved from the UBS to the analysis engine
6. Accepts analysis results from the analysis engine
7. Stores then sends the analysis results to a Feed 

The feed that analysis results are sent to is specified by Feed ID in your configuration file.

#### Data Flow for  Analysis Utility's`analyze` command

![Data Flow within the Binary Analysis Toolkit](https://github.com/carbonblack/cbc-binary-toolkit/wiki/images/BAT_Data_Flow.jpeg)
### Built-in State Management Database
We've included a built-in example for managing the state of hashes you've input for analysis. The example uses SQLite3 with two tables:

 1. `run_state`: tracks checkpoints as hashes travel through the toolkit

 2. `report_item`: stores Reports queued for dispatch to the Carbon Black Cloud.

### Using the Built-in State Management Database
This is how you use the persistor

### Example YARA Analysis Engine 
These are details of the YARA engine we included

### How to use the example YARA Analysis Engine
What YARA is
Changing the rules
Where to find good rules

## How to use Out of the Box Functionality

```console
user@machine:~$ cbc-binary-analysis analyze --file path/to/hashes.csv

user@machine:~$ cbc-binary-analysis analyze --file path/to/hashes.json

user@machine:~$ cbc-binary-analysis analyze --list ["hashone64charslong", "hashtwo64charslong"]
```

For all command line options, see the [`Running Binary Analysis tool`](https://github.com/carbonblack/cbc-binary-toolkit/blob/develop/README.md#running-binary-analysis-tool) section in the README for detailed usage, or run `cbc-binary-analysis --help` from your terminal.


## Roughly expected performance 

# Configuring CBAPI credentials 

# Configuring YARA rules 

# Links to repos with good rules 

# How to get binaries? 

# How to create feeds 

# How to use configuration file 

# Where to go for more detailed info 