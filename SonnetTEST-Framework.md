### Configuration file - sonnettest.properties
It is a key value pair supported by java properties.  User can define keys that can be consumed within the code.  Framework expects certain keys including value that is used within the framework.   In the absence of the same or invalid path, default path will be considered.

Project workspace will be considered as _**default path**_.

### TestNG Unit Testing Framework
It will be used in the driver scripts.   Driver script should _extend_ _**"SonnetTestnNGBase"**_ to take advantage of TestNG features.  User is allowed to override methods in _SonnetTestnNGBase_.  Pl discuss with testing competency team before implementing the same.

### Design test scripts / page objects
The class should _extend_ _**SonnetElementBase**_ to find all functions / methods required to write scripts.

