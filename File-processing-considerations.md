Here's the default set of assumptions we're making about file-processing and handling:

* APIs doing async will be promise based
* As much as possible consumers of any file-related APIs should not have to care about managing file-handles.
* Where supported we'll use streams for file data.