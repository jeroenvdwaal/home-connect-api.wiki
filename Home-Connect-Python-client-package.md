This repository contains a Python client package for [Home Connect](https://home-connect.com). To use the client package, register a developers account via this [link](https://developer.home-connect.com). The home_connect_api package is [published](https://pypi.org/project/home-connect-api/) on PyPI. The library is fully generated from the [Home Connect OpenAPI/Swagger specification](https://apiclient.home-connect.com/hcsdk-production.yaml). 

Some details on generating the package. The program used is `swagger-codegen-cli`. A small file swagger_config.json contains the package name: `{ "packageName": "home_connect_api" }`

The following command creates the package:

```bash
java -jar swagger-codegen-cli-3.0.19.jar generate -i hcsdk-production.yaml -o generated -l python -c swagger_config.json
```


 

