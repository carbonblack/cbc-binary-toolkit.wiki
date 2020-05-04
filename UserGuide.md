# CBC Binary Toolkit User's Guide

## Who is this for?
Those who want to get up and running with the built-in functionality provided with the toolkit. This includes how to use the example YARA Analysis Engine, as well as details of the built-in SQLite State Management database, and other components.

## Where do I go if I have questions?
Review the [troubleshooting](#troubleshooting) section if something isn't working as expected.

# Index
- [Configuring CBAPI Credentials](#configuring-cbapi-credentials)
- [Getting Started Out of the Box](#getting-started-out-of-the-box)
- [Configuring YARA rules](#configuring-yara-rules)
- [How to create a Feed](#how-to-create-a-feed)
- [How to use the configuration file](#how-to-use-the-configuration-file)
- [Troubleshooting](#troubleshooting)

# Configuring CBAPI credentials 


# Getting Started Out of the Box 
This section includes 

**1. Components Included Out of the Box**
* Analysis Utility
* Built-in State Management Database
* YARA analysis engine

**2. How to use Out of the Box Functionality**
* Editing your configuration file
* Running the analysis utility
## Assumptions  
These are the assumptions we make when using this system as-is:
1. The Toolkit has been installed via pip

`pip install cbc-binary-toolkit` 

2. You have [configured CBAPI](#configuring-cbapi-credentials)
3. The built-in examples are being used for execution, including the **Analysis Utility**, **Built-in State Management Database**, and **YARA Analysis Engine**.

## Components Included Out of the Box
The toolkit can be run with minimal configuration out of the box. We've included an example **a. Analysis Utility** that uses a **b. Built-in State Management Database** and **c. YARA Analysis Engine** to show what is possible. 


### a. Analysis Utility
The analysis utility is your entry point to the toolkit. Through command line arguments, you can `analyze` hashes, `clear` hashes from the state management database that have already been analyzed, or `restart` analyzing hashes if an error occurs during runtime and some hashes aren't fully analyzed.

See the [`How to use Out of the Box Functionality`](https://github.com/carbonblack/cbc-binary-toolkit/wiki/UserGuide#how-to-use-out-of-the-box-functionality) section below for instructions on running the utility.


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

### b. Built-in State Management Database
We've included a built-in example for managing the state of hashes you've input for analysis. The example uses SQLite3 with two tables:

 1. `run_state`: tracks checkpoints as hashes travel through the toolkit

 2. `report_item`: stores Reports queued for dispatch to the Carbon Black Cloud.

As a user, you will not interact with the state management database.

### c. Example YARA Analysis Engine 
The YARA analysis engine is using the `yara` Python package. [YARA](https://virustotal.github.io/yara/) is a rule-based static analysis method. With string matching, you can categorize binaries and assign different severities to different categories or rules. 

The engine accepts binary metadata **Link to BinaryMetadataSchema**, which contains a link to download the binary from AWS S3. After downloading, the binary is checked against the rules in the `rules_file`. The location of the rules file is specified in your `engine:` configuration **Link to Editing your configuration file, or just say read on for more info**

![Data Flow within the Binary Analysis Toolkit](https://github.com/carbonblack/cbc-binary-toolkit/wiki/images/YARAFlow.png)

#### How to use the example YARA Analysis Engine

The example YARA engine is located at `cbc_binary_toolkit_examples/engine/yara_local/yara_engine.py`. It uses one rule, called `CompanyMatch`. 
![Example CompanyMatch YARA Rule](https://github.com/carbonblack/cbc-binary-toolkit/wiki/images/exampleRule.png)
This rule looks in a binary for the case-insensitive strings "microsoft" or "google". The rule has a low severity value of 2, because these are not signs of malicious behavior. 

To use this example engine, copy the values from `cbc_binary_toolkit_examples/engine/yara_local/conf.yaml.example` to your toolkit configuration file and replace `feed_id` with a real Feed ID. For reference, the example YARA configuration is below.
```
engine:
  name: Yara
  feed_id: example-feed-id
  type: local
  _provider: cbc_binary_toolkit_examples.engine.yara_local.yara_engine.YaraFactory
  rules_file: __file__/example_rule.yara
```

Many open and closed source repositories of useful YARA rules are available online. To make the example more useful, edit the `example_rule.yara` file and add more rules. You may also edit the `rules_file` value in your `engine:` configuration to use a different rules file.

## How to use Out of the Box Functionality
After installing the toolkit through pip, first edit your configuration file, and then the toolkit can be run. 

### Editing your configuration file
The analysis utility can be supplied with the `--config` parameter or `-c` flag to specify where to find your configuration file. If you do not specify a path to a configuration file, the analysis utility defaults to  `../carbonblackcloud/binary-sdk/binary-analysis-config.yaml.example`

### Configuration fields
#### `carbonblackcloud`
| Parameter | Definition | Format |
| ------------ | ------------ | --- |
| `url`          | Base URL of your Carbon Black Cloud server | https://defense-<environment\>.conferdeploy.net |
| `api_token`    | Concatenated API Key ID and Secret Key | [API Key ID] / [API Secret Key] `ABCDE12345/ABCDEFGHIJKLMNOPQRSTUVWX` |
| `org_key`     | Organization's Org Key, found in console | ABCDEFGH |
| `ssl_verify`  | Use SSL to verify connection to Carbon Black Cloud | True or False | 
| `expiration_seconds` | How long links to download binaries from AWS S3 should be valid for, in seconds | Integer | 

#### `carbonblackcloud` parameter explanations

`url` will be in the form `https://defense-<environment>.conferdeploy.net/`, where `<environment>` is `prod02`, `prod03`, `prod05`, etc. 

`api_token` will be a concatenation of an API Key ID and API Key Secret Key. The API key must have access to ThreatHunter Feeds and the Unified Binary Store. This can be achieved by setting the key to have `API` Access Level Type, or with a Custom (RBAC) Access Level with `threathunter.feeds` , `ubs.org.sha256` and `ubs.org.file` permissions. **[ARE ALL THREE NEEDED?]**

`org_key` can be found in your Carbon Black Cloud Console, under `Settings -> API Access -> API Keys`.

`ssl_verify` can be either `True` or `False`, depending on if you want to verify your connection with the Carbon Black Cloud via SSL.

`expiration_seconds` is how long the links to download binaries from AWS S3 will be valid for. This may need to be adjusted depending on how quickly your analysis engine can process binaries. With the included YARA analysis engine, `3600` seconds (60 minutes) is sufficient.

### `database`
| Parameter | Definition | Format |
| ------------ | ------------ | --- |
| `_provider` | Class name of your chosen persistence provider. Default is the built-in `cbc_binary_toolkit.state.builtin.Persistor` | Fully-qualified class name | 
| `location` | Pathname of the database file to be opened. Default is ":memory", where the database is stored in RAM | path-like object | 

To get up and running quickly, use the built-in `cbc_binary_toolkit.state.builtin.Persistor`  persistence provider.

### `engine` **(Probably incorrect info for `type`)**
| Parameter | Definition | Format |
| ------------ | ------------ | --- |
| `name` | Name of your analysis engine | String | 
| `feed_id` | The Feed ID where the toolkit should send analysis results to | 21 Alphanumeric characters, retrieved from Carbon Black Cloud Feed API **Add link to Feed API and creating a feed tutorial** | 
| `type` | Whether the analysis engine is running locally or remotely. Only `local `analysis is currently supported. | `local` or `remote (made remote up)` | 
| `_provider` | Class name of your chosen analysis engine | Fully-qualified class name |

The `engine` section of your configuration file is extensible -- you may add or remove parameters and adjust the analysis utility code accordingly. See the Developer Guide for more information on custom parameters. **Add link to Developer Guide**

For example, the YARA analysis engine requires a `rules_file` parameter to tell the engine where to look for YARA rules.

| Parameter for YARA | Definition | Format |
| ------------ | ------------ | --- |
| `rules_file` | Location of file containing YARA rules | path-like object |

### Running the Analysis Utility

#### Analyze
```console
user@machine:~$ cbc-binary-analysis analyze --file path/to/hashes.csv
```
Here, we tell the toolkit we want to `analyze` a `--file`, and give the path to our file containing hashes. In this case, our hashes were stored in a CSV file, but we can also use a JSON string containing hashes.
```
user@machine:~$ cbc-binary-analysis analyze --list ["hashone64charslong", "hashtwo64charslong"]
```

#### Clear
Clear all Reports from the persistor:
```console
user@machine:~$ cbc-binary-analysis clear
```

Clear Reports from the persistor completed after a specific timestamp. Timestamp must be in ISO 8601 date format (`YYYY-MM-DD HH:MM:SS.SSS`):
```console
user@machine:~$ cbc-binary-analysis clear --timestamp 2020-01-02 10:30:00.000
```
#### Restart
Resume analysis on hashes that have already been ingested, but did not finish analysis and sending the results to the Carbon Black Cloud:
```console
user@machine:~$ cbc-binary-analysis restart
```
For all command line options, see the [`Running Binary Analysis tool`](https://github.com/carbonblack/cbc-binary-toolkit/blob/develop/README.md#running-binary-analysis-tool) section in the README for detailed usage, or run `cbc-binary-analysis --help` from your terminal.


## Roughly expected performance 


# Configuring YARA rules 

# How to get binaries? 

# How to create feeds 

# How to use configuration file 

# Where to go for more detailed info 