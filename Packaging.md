###Modules

The application shall be divided to a number of modules to encapsulation and reusability of functions. Common routines shall be identified and designed to be shared.  The following aspects shall be developed separately:

1. Business Objects - Main Entities
<pre>
This would be the core set to contain the business functions and features.
A separate package may be designed to control and manage business configuration settings which will be shared
across the various business entities.
</pre>
1. Generic Validation
1. Transaction Management
1. Message management
1. Exception Handling
1. Logging