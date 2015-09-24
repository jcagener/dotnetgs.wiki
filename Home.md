## Gettings Started with Dot Net MVC (from a legacy environment)

<pre>
The objective of this project is to identify the various concerns when 
creating a Dot Net platform to run an existing business application.  
As a starting point the MVC design pattern will be used as the guiding 
principle.
</pre>

### The Application
The application requires database and shall provide online and batch processes.

### Online Interface

**DESIGN OVERVIEW**

>The application shall be implemented using a combination of Web API and Web UI.  The former shall provide the
>data facility while the latter shall provide the rendering service.  Decoupling the two would allow development
>activities to be started at the same time with the final stages being devoted to the coupling of the two.
</pre>

The following aspects will need to be addressed

1. [User Experience (UX)](../wiki/User-Experience)
1. Session Management
1. Batch Process Management

### Batch Process

**DESIGN OVERVIEW**

>The batch processes shall have an online interface to allow authorised users to control and manage batch process
>in terms of scheduling, verifying outputs and investigating exceptions.  While most batch processes are designed
>to run from a fixed schedule, some may be invoked by online events and/or requests.  For the latter, an online
>interface shall be provided to indicate to the user the start, progress and completion of such a batch process.
>An example of this may be a generation of an ad-hoc reports.

 
1. Scheduling
1. Reports
1. Logging

### Software Modules (Packages)
1. [Packaging](../wiki/Packaging)
1. Database access
1. Collection Processing
1. Exception Handling
1. Logging


### Development Standards

1. Coding Standards

    1. C#
    1. Javascript
    1. HTML/CSS

1. Testing
1. Documentation