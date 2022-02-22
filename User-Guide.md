# Carbon Black Cloud Binary Toolkit User Guide
## Who is this for?
Those who want to get up and running with the built-in functionality provided with the Toolkit. This includes how to use the example YARA Analysis Engine, as well as details of the built-in SQLite State Management database, and other components.

## Where do I go if I have questions?
Review the [troubleshooting](./Troubleshooting) section if something isn't working as expected. If you want to modify the Toolkit, see the [Developer Guide.](https://github.com/carbonblack/cbc-binary-Toolkit/wiki/Developer-Guide)

## In what order should I follow the guide?
Generally,

1. Install [CBC Python SDK](https://github.com/carbonblack/carbon-black-cloud-sdk-python) via pip, if you don't already have it
    - `pip install carbon-black-cloud-sdk`
    - follow the [CBC Python SDK README](pip install carbon-black-cloud-sdk) for setup instructions
2. Install the toolkit via pip
    - `pip install cbc-binary-toolkit`
3. [Configure API Access](./API-Access)
4. [Create a Feed](./Creating-a-Feed) to send analysis results to
5. [Edit your configuration file](./Getting-Started-Out-of-the-Box#editing-your-configuration-file)
6. [Configure YARA rules](./Configuring-Yara-Rules) (optional)
7. [Run the analysis utility](./Getting-Started-Out-of-the-Box#running-the-analysis-utility)


## Pages

* [API Access](./API-Access)
* [Getting Started](./Getting-Started-Out-of-the-Box)
* [Configuring YARA Rules](./Configuring-Yara-Rules)
* [Creating a Feed](./Creating-A-Feed)
* [Troubleshooting](./Troubleshooting)

## Assumptions  
1. The Toolkit has been installed via pip

`pip install cbc-binary-toolkit` 

2. You have [configured a Carbon Black API Key](./API-Access)

3. You have read the [README](https://github.com/carbonblack/cbc-binary-toolkit/blob/develop/README.md) and installed the requirements via pip

4. The built-in examples are being used for execution, including the **Analysis Utility**, **Built-in State Management Database**, and **YARA Analysis Engine**.