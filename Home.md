# Carbon Black Cloud Binary Toolkit

Please read the [README](https://github.com/carbonblack/cbc-binary-toolkit/blob/develop/README.md) before using this Wiki.

This Wiki includes a User Guide and a Developer Guide. The guides include instructions for running the Carbon Black Cloud Binary Toolkit (i.e. Toolkit) and guidelines for how to modify the Toolkit to suit your needs. 

## Why would I use this toolkit?
The toolkit provides a quickly configurable and extensible way to improve the continuous monitoring of endpoints. By analyzing the binaries that endpoints encounter, you can add that threat intelligence to a [Feed](https://developer.carbonblack.com/reference/carbon-black-cloud/cb-threathunter/latest/feed-api/) that can be continuously monitored through [Watchlists](https://developer.carbonblack.com/reference/carbon-black-cloud/cb-threathunter/latest/watchlist-api/).

The example YARA analysis engine included with the toolkit provides a way to improve that monitoring with minimal setup.

For details on the expected performance of CBC Binary Toolkit see [Performance Metrics](Performance-Metrics)

## I want to...

### Get Up and Running Quickly
**[User Guide](User-Guide)**

For those looking to use the Toolkit to analyze binaries captured by Carbon Black Cloud.

### Modify the Toolkit
**[Developer Guide](Developer-Guide)**

For those looking to extend the code of the Toolkit.