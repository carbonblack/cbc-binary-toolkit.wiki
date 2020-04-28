## Replacing the Analysis Engine

If you wish to use an analysis tool other than the supplied YARA engine for analyzing binary data, you would want to implement a new analysis engine, then configure the Binary Analysis Toolkit to use it.  For instance, you might want to write an engine that would submit binary data to a third-party service for analysis.

### Implementing a New Analysis Engine

You will have to implement two object classes in Python:

* The [engine object](ref/EngineObjectInterface), which will be called for each binary to be analyzed and return back a series of Indicators of Compromise (IOCs) to be reported.
* The [engine factory object](ref/EngineFactoryObjectInterface), which will be called at toolkit startup to load your engine object and configure it for use.

These object classes should be placed somewhere that the Binary Analysis Toolkit code can find them, for example, on the `PYTHONPATH`.

### Configuring the Analysis Engine

All configuration information for your analysis engine should be located in the `engine:` section of the configuration file.  Your engine may make free use of any property name under this section, except for the special property name `type:` and any property names beginning with an underscore character.

The special property name `_provider:` under the `engine:` section should contain the fully-qualified class name of your _engine factory object,_ which the engine manager code will load and then call to create your _engine object._

As part of the creation process, your engine factory object will be passed a [Config object](ref/ConfigObject), which will point to the `engine:` section of the configuration file. You can use the methods of this object to read any of the configuration properties you have defined.

_**N.B.:** In this implementation, the `type:` value under the `engine:` section **must** be set to the string "local". Otherwise, the engine creation code will fail._