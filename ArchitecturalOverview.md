## Binary Toolkit Architectural Overview

![Architectural Diagram](https://github.com/carbonblack/cbc-binary-toolkit/wiki/images/binary-toolkit-arch.png)

The above diagram shows the various components of the Binary Toolkit, as described below.

### Command-Line Interface (CLI)

Receives the initial input from the user and sets the rest of the pipeline going.

### Deduplication

Takes the received hash values and checks them against the database. Hashes that have already been analyzed are not analyzed again.

### Carbon Black Cloud Data Retrieval

### Analysis Engine

### Reporting

### Database (Persistence)