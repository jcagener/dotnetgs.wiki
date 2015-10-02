The Application solution will be divided into two projects - the Web API and the Web UI.  Below are the list of artifacts to be developed under each project.

### Web API

The API shall contain all the business operations required to implement the solution.  These operations could be the direct endpoints invoked by the users or environmental operations as required by the application such as setting configurations and references.


### Web UI

The UI shall contain all the visual interface including navigation. As a client, it totally relies on the API for its data needs.  Meaning, it should not contain any code to directly access the database, nor implement critical business processing.  However, it may be relegated the task of data validation and transformation to minimize the amount of invalid data reaching the API.  