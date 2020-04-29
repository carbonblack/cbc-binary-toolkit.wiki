# CBC Binary Toolkit User's Guide

This guide is for those who want to get up and running with the built-in functionality provided with the toolkit. This includes how to use the example YARA Analysis Engine, as well as details of the built-in SQLite State Management database, and other components.

## How to use the out of the box functionality of the Binary Analysis Toolkit 

### Assumptions  
These are the assumptions we make when using this system OOB
1. Assumption 1
2. Assumption 2
### What’s provided OOB 

#### Built-in State Management Database
We've included a built-in example for managing the state of hashes you've input for analysis. The example uses SQLite3 with two tables:

 1. `run_state`: tracks checkpoints as hashes travel through the toolkit

 2. `report_item`: stores Reports queued for dispatch to the Carbon Black Cloud.

#### Using the Built-in State Management Database
This is how you use the persistor

#### Example YARA Analysis Engine 
These are details of the YARA engine we included

#### How to use the example YARA Analysis Engine
What YARA is
Changing the rules
Where to find good rules

### Roughly expected performance 

## Configuring CBAPI credentials 

## Configuring YARA rules 

## Links to repos with good rules 

## How to get binaries? 

## How to create feeds 

## How to use configuration file 

## Where to go for more detailed info 