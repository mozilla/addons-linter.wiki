We should try and list out all the validation rules we know of by file type. E.g. .js, .rdf, .manifest etc.


## Themes [testcases/themes.py](https://github.com/mozilla/amo-validator/blob/master/validator/testcases/themes.py)

| Rule name | Addon type | Description | File Type | 
| --------- | ---------- | ----------- | --------- | 
| invalid_chrome_manifest_subject | theme |  The subject triple must be 'skin' or 'style' | chrome.manifest |

## Target Versions [testcases/targetapplication.py](https://github.com/mozilla/amo-validator/blob/master/validator/testcases/targetapplication.py)

| Rule name | Addon type | Description | File Type |
| --------- | ---------- | ----------- | --------- |
| invalid_min_version | addon? |  The minimum version that was specified is not an acceptable version number for the Mozilla product that it corresponds with. | install.rdf | 
| invalid_max_version | addon? |  The maximum version that was specified is not an acceptable version number for the Mozilla product that it corresponds with. | install.rdf | 
