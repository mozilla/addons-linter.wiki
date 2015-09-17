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
| invalid_version_order | addon? | The version numbers provided for the application in question are not in the correct order. The maximum version must be greater than the minimum version.' | install.rdf | 
| missing_minversion | addon? | Missing minVersion property. A targetApplication element is missing its minVersion property. This may cause it to be ignored as invalid. | install.rdf | 
| missing_maxversion | addon? | Missing maxVersion property. A targetApplication element is missing its maxVersion property. This may cause it to be ignored as invalid. | install.rdf | 
| duplicate_targetapps | addon? | Found duplicate <em:targetApplication> elements. Multiple targetApplication elements were found in the install.manifest file that refer to the same application GUID. There should not be duplicate target applications entries. | install.rdf | 
| no_mozilla_support | addon? | None of the target applications listed in                     'install.rdf are supported Mozilla products. At least one official Mozilla product must be supported for inclusion on addons.mozilla.org. See [appversions](https://addons.mozilla.org/firefox/pages/appversions/) for more information on supported target applications on AMO.' | install.rdf | 
