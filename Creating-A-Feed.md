This section includes creating a Feed with:

1. [cURL](#curl)
2. [CBAPI-Python Example Script](#cbapi-example-script)
3. [API Requests in Postman](#api-requests)

## cURL
```console
user@machine:~$ curl --location --request POST 'https://defense-<environment>.conferdeploy.net/threathunter/feedmgr/v2/orgs/MY_ORG_KEY/feeds' \
--header 'X-Auth-Token: MY_API_SECRET_KEY/MY_API_KEY_ID' \
--header 'Content-type: application/json' \
--header 'Content-Type: text/plain' \
--data-raw '{"feedinfo": {"name": "Binary Analysis Feed", "owner": "Developer Relations", "provider_url": "https://www.carbonblack.com", "summary": "Binary Analysis YARA Results", "category": "Analysis"},
 "reports": []}
'

> Feed object, bound to https://defense-<environment>.conferdeploy.net.
-------------------------------------------------------------------------------

                  access: private
                category: Analysis
                      id: jVxpUZ32SGKidfTNNDFuVr
                    name: Binary Analysis Feed
                   owner: ABCDEFGH
            provider_url: https://www.carbonblack.com/
            source_label: None
                 summary: Binary Analysis YARA Results
```

When using the cURL example, it is recommended that you copy the cURL command into a text editor, substitute in your values, and then copy the command to your command line interface.

Your API Key must have CREATE `threathunter.feed` permissions to create a Feed. See the [Carbon Black Cloud Authentication Guide](https://developer.carbonblack.com/reference/carbon-black-cloud/authentication/) for more info.
 
## CBAPI Example Script
The Python bindings for CBAPI ([CBAPI-Python](https://github.com/carbonblack/cbapi-python)) include an [example to create a feed](https://github.com/carbonblack/cbapi-python/blob/master/examples/threathunter/create_feed.py) through the command line. Clone the CBAPI-Python repository to your machine and install via `pip install cbapi` to use the example scripts.

Be sure to read the [CBAPI-Python README](https://github.com/carbonblack/cbapi-python) before using this example.

```console
user@machine:~$ python cbapi-python/examples/threathunter/create_feed.py --name="Binary Analysis Feed" --owner="Developer Relations" --url="https://www.carbonblack.com/" --summary="Binary Analysis YARA Results" --category="Analysis"

> Feed object, bound to https://defense-<environment>.conferdeploy.net.
-------------------------------------------------------------------------------

                  access: private
                category: Analysis
                      id: jVxpUZ32SGKidfTNNDFuVr
                    name: Binary Analysis Feed
                   owner: ABCDEFGH
            provider_url: https://www.carbonblack.com/
            source_label: None
                 summary: Binary Analysis YARA Results
```

The `id` is listed in the output of the example script. Copy this value into `feed_id` in your configuration file.
## API Requests

[Postman](https://www.postman.com/) is a useful tool for sending API requests through a GUI. You can import this [ThreatHunter Feed Operations Collection](https://www.getpostman.com/collections/1c10645bc25d378af243) via url. 

![Importing a Collection into Postman](https://github.com/carbonblack/cbc-binary-toolkit/wiki/images/postman.gif)

In Postman, use the "Create new private feed" request to make a new feed. Be sure to update the `X-Auth-Token` header to use your API token, and the Body of the request with details you want.
