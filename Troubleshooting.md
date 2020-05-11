This section covers some common errors you may run into as you use the Toolkit.

### Received error code 403 from API: 
If you receive an API response similar to:

```{"error_code": "FORBIDDEN", "message": "Connector ID A1B2C3D4E5 does not have permission ubs.org.file and action READ on org key ABCDEFGH"}```

Ensure your API Key has the [required permissions](./API-Access#option-2-create-a-custom-rbac-access-level).

### yara_engine: Attempted to init engine with non matching engine config

Ensure your engine `name` is `Yara` in your configuration file.

```
engine:
	name: Yara
	feed_id: example-feed-id
	type: local
    _provider: cbc_binary_toolkit_examples.engine.yara_local.yara_engine.YaraFactory
  ```

### Exiting as default example config file could not be found and no alternative was specified

Make sure the default `binary-analysis-config.yaml.example` configuration file is in the `config` folder, or specify a custom configuration file with the [`--config` command line argument](https://github.com/carbonblack/cbc-binary-toolkit/wiki/Getting-Started-Out-of-the-Box#editing-your-configuration-file).

### Error downloading hashes from Unified Binary Store: Received a network connection error...

Check your internet connection and retry.