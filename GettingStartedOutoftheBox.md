# Getting Started Out of the Box 
This section includes 

**1. [Components Included Out of the Box](#components-included-out-of-the-box)**
* Analysis Utility
* Built-in State Management Database
* YARA analysis engine

**2. [How to use Out of the Box Functionality](#how-to-use-out-of-the-box-functionality)**
* Editing your configuration file
* Running the analysis utility
### Assumptions  
These are the assumptions we make when using this system as-is:
1. The Toolkit has been installed via pip

`pip install cbc-binary-toolkit` 

2. You have [configured CBAPI](#configuring-api-access)
3. The built-in examples are being used for execution, including the **Analysis Utility**, **Built-in State Management Database**, and **YARA Analysis Engine**.

## Components Included Out of the Box
The toolkit can be run with minimal configuration out of the box. We've included an example **Analysis Utility** that uses a **Built-in State Management Database** and **YARA Analysis Engine** to show what is possible. 


### Analysis Utility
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

### Built-in State Management Database
We've included a built-in example for managing the state of hashes you've input for analysis. The example uses SQLite3 with two tables:

 1. `run_state`: tracks checkpoints as hashes travel through the toolkit

 2. `report_item`: stores Reports queued for dispatch to the Carbon Black Cloud.

As a user, you will not interact with the state management database.

### Example YARA Analysis Engine 
The YARA analysis engine is using the `yara` Python package. [YARA](https://virustotal.github.io/yara/) is a rule-based static analysis method. With string matching, you can categorize binaries and assign different severities to different categories or rules. 

The engine accepts [binary metadata](https://github.com/carbonblack/cbc-binary-toolkit/wiki/BinaryMetadataSchema), which contains a link to download the binary from AWS S3. After downloading, the binary is checked against the rules in the `rules_file`. The location of the rules file is specified in the `engine:` section of your configuration file.

![Data Flow within the Binary Analysis Toolkit](https://github.com/carbonblack/cbc-binary-toolkit/wiki/images/Yara_Flow.png)

#### How to use the example YARA Analysis Engine

The example YARA engine is located at `cbc_binary_toolkit_examples/engine/yara_local/yara_engine.py`. It uses one rule, called `CompanyMatch`. 

```
rule CompanyMatch
{
	meta:
		sev = 2
	strings:
		$microsoft = "microsoft" nocase
		$google = "google" nocase

	condition:
		$microsoft or $google
}
```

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

Many open and closed source repositories of YARA rules are available online. To make the example more useful, edit the `example_rule.yara` file and add more rules. You may also edit the `rules_file` value in the `engine:` section of your configuration file to use a different rules file. See [Configuring YARA Rules](#configuring-yara-rules) for detailed instructions.

## How to use Out of the Box Functionality
After installing the toolkit through pip, you must edit your configuration file. 

### Editing your configuration file
The analysis utility can be supplied with the `--config` parameter or `-c` flag to specify where to find your configuration file. If you do not specify a path to a configuration file, the analysis utility defaults to  `cbc-binary-toolkit/config/binary-analysis-config.yaml.example`

At the very least, you must modify the `carbonblackcloud` and `engine` sections to make the toolkit functional.

### Configuration fields
#### `carbonblackcloud`
| Parameter | Definition | Format | Example Value |
| ------------ | ------------------- | --- | ----- |
| `url`          | Base URL of your Carbon Black Cloud server | https://defense-<environment\>.conferdeploy.net | `https://defense-prod05.conferdeploy.net` |
| `api_token`    | Concatenated API Secret Key and API Key ID | [API Secret Key] / [API Key ID]|`ABCDEFGHIJKLMNOPQRSTUVWX/ABCDE12345` |
| `org_key`     | Organization's Org Key, found in console | 8 alphanumeric characters | `ABCDEFGH` |
| `ssl_verify`  | Use SSL to verify connection to Carbon Black Cloud | True or False | `True` |
| `expiration_seconds` | How long links to download binaries from AWS S3 should be valid for, in seconds | Integer | `3600` |

#### `carbonblackcloud` parameter explanations

`url` will be in the form `https://defense-<environment>.conferdeploy.net/`, where `<environment>` is `prod02`, `prod03`, `prod05`, etc. 

`api_token` will be a concatenation of an API Secret Key and API Key ID. See [Credentials in Configuration File](#credentials-in-configuration-file) for more detail. 

`org_key` can be found in your Carbon Black Cloud Console, under `Settings -> API Access -> API Keys`.

`ssl_verify` can be either `True` or `False`, depending on if you want to verify your connection with the Carbon Black Cloud via SSL.

`expiration_seconds` is how long the links to download binaries from AWS S3 will be valid for. This may need to be adjusted depending on how quickly your analysis engine can process binaries. With the included YARA analysis engine, `3600` seconds (60 minutes) is more than sufficient.

### `database`
| Parameter | Definition | Format |
| ------------ | ------------ | --- |
| `_provider` | Class name of your chosen persistence provider. Default is the built-in `cbc_binary_toolkit.state.builtin.Persistor` | Fully-qualified class name | 
| `location` | Pathname of the database file to be opened. Default is ":memory", where the database is stored in RAM. | path-like object | 

The default `:memory` location means there is no state maintained between runs. If you want persistence between runs, use a local database file.

To get up and running quickly, use the built-in `cbc_binary_toolkit.state.builtin.Persistor`  persistence provider.

### `engine` 
| Parameter | Definition | Format | Example Value |
| ------------ | -------------------- | --- | ---- |
| `name` | Name of your analysis engine. Used in [engine responses](https://github.com/carbonblack/cbc-binary-toolkit/wiki/EngineResponseSchema) and referenced in reports sent to Carbon Black Cloud. | String | `"Yara"`
| `feed_id` | The [Feed ID](#how-to-create-a-feed) where the toolkit should send analysis results to. Can be retrieved from [Carbon Black Cloud Feed API](https://developer.carbonblack.com/reference/carbon-black-cloud/cb-threathunter/latest/feed-api/) | 21 alphanumeric characters| `578FTEQBNWSHCPGIXD4R3`
| `type` | Whether the analysis engine is running [locally or remotely](https://github.com/carbonblack/cbc-binary-toolkit/wiki/ReplacingTheAnalysisEngine#local-vs-remote-analysis-engines). Only `local `analysis is currently supported. | `local` | `local`
| `_provider` | Class name of your chosen analysis engine | Fully-qualified class name | `cbc_binary_toolkit_examples.engine.yara_local.yara_engine.YaraFactory`

The `engine` section of your configuration file is extensible -- you may add or remove parameters and adjust the analysis utility code accordingly. See the [Developer Guide](https://github.com/carbonblack/cbc-binary-toolkit/wiki/DeveloperGuide) for more information.

For example, the YARA analysis engine requires a `rules_file` parameter to tell the engine where to look for YARA rules.

| Parameter for YARA | Definition | Format | Example Value | 
| ------------ | ------------ | --- | ---- |
| `rules_file` | Location of file containing YARA rules | path-like object | `__file__/example_rule.yara` |

### Running the Analysis Utility

#### Analyze

There are two options for inputting hashes into the toolkit: 
1. CSV file with one hash per line:
```console
user@machine:~$ cbc-binary-analysis analyze --file path/to/hashes.csv
```
Here, we tell the toolkit to `analyze` a `--file`, and give the path to our CSV file containing hashes, with one per line.

2. JSON string containing hashes:

```
user@machine:~$ cbc-binary-analysis analyze --list ["hashone64charslong", "hashtwo64charslong"]
```
Enclose each hash in quotes, and wrap the whole list in brackets.

#### Clear
Clear all Reports from the persistor:
```console
user@machine:~$ cbc-binary-analysis clear
```

Clear Reports from the persistor completed before a specific timestamp. Timestamp must be in ISO 8601 date format (`YYYY-MM-DD HH:MM:SS.SSS`):
```console
user@machine:~$ cbc-binary-analysis clear --timestamp 2020-01-02 10:30:00.000
```

A confirmation prompt will ask to confirm the clearing of reports. To skip this prompt, use the `--force` flag:

```console
user@machine:~$ cbc-binary-analysis clear --force
```

The force flag can be used with or without a specific `timestamp`.
#### Restart
Resume analysis on hashes that have already been ingested, but did not finish analysis and sending the results to the Carbon Black Cloud:
```console
user@machine:~$ cbc-binary-analysis restart
```
For all command line options, see the [`Running Binary Analysis tool`](https://github.com/carbonblack/cbc-binary-toolkit/blob/develop/README.md#running-binary-analysis-tool) section in the README for detailed usage, or run `cbc-binary-analysis --help` from your terminal.
