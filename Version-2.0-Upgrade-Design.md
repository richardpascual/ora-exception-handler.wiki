# Oracle Exception Handler:  Upgrade (2014)

After observing its use in multiple environments, some new requirements and concepts have surfaced this last three years that would be great to implement.  Since this project first started in 2011, the Oracle RDBMS has jumped up two full versions (10g to 11g and 12c).  It would be great to add some functionality to our current version so that its feature set remains relevant.


## Planned PL/SQL Features

The following Oracle PL/SQL Built-in packages and objects should make the _ORA-EXCEPTION-HANDLER_ easier to modify, implement and maintain over time.  In addition, they offer a repeatable pattern for putting hooks into any PL/SQL source code for more granular, detail level exception logging and handling.

> **DBMS_APPLICATION_INFO**:  Application developers can use the DBMS_APPLICATION_INFO package with Oracle Trace and the SQL trace facility to record names of executing modules or transactions in the database for later use when tracking the performance of various modules and debugging. [Sourced from: Oracle.com](http://docs.oracle.com/cd/B19306_01/appdev.102/b14258/d_appinf.htm).  There are three different values tracked by these identifying properties:  CLIENT_INFO, MODULE AND ACTION

**Some Code Examples of How to Track Application State**

The usefulness of these three identifying properties (client_info, module and action) is that they can be set at any time by the same few lines of code no matter what package you are tracking.  Additional tracking hooks can be set at one line per instance.  This is how it might look in a PL/SQL stored procedure (this block has not been tested, but it's pretty close.  You can find this chunk in one of my [Github Gists:Example of implementation of DBMS_APPLICATION_INFO in Oracle PL/SQL (10g and later)](https://gist.github.com/richardpascual/b8674881dac0280f606d).


    CREATE or REPLACE PROCEDURE PROCESS_TWEET_LOG is
        c_client_info   constant   V$SESSION.CLIENT_INFO%TYPE := 'DEV-DATABASE, OPS408 SCHEMA';      
        c_module_name   constant   V$SQLAREA.MODULE_NAME%TYPE := 'PROCESS_TWEET_LOG';
        l_action        V$SQLAREA.ACTION%TYPE:= null;

    BEGIN
        DBMS_APPLICATION_INFO.SET_CLIENT_INFO (client_info => c_client_info); 
        DBMS_APPLICATION_INFO.SET_MODULE ( module_name => c_module_name, action_name => l_action );
 
      -- Initialize Twitterizer
         l_action:= 'LoadTweetLog';
         DBMS_APPLICATION_INFO.SET_ACTION (action_name => l_action);

      ... begin Tweet Log Loading Process here.
           <more PL/SQL Code here>
      -- Count Tweets by seven demographic dimensions
         l_action:= 'CountBySeven';
         DBMS_APPLICATION_INFO.SET_ACTION (action_name => l_action);

      ... begin Tweet Log Counting Process here.
          <more PL/SQL Code here>
      ...
      EXCEPTION
         WHEN OTHERS THEN
            err_pkg.handle;

    END;

In this example notice that the self-declared values of `MODULE` and `CLIENT_INFO` were set up as constant values.  These can also change, but it is helpful to reserve the higher-level values of the name to hold something in common if they are from the same package object at the very least.  Whatever is put into these buckets can be anything, but some sort of taxonomy will help with troubleshooting from data that is reported.  An example hierarchy:

> `SCHEMA/INSTANCE (client-info) > PACKAGE (module) > ACTION (procedure/function)`

or if more info is needed within the procedure/function itself, just reassign: 

1. `CLIENT_INFO` to `PACKAGE`
2. `MODULE` to `PROCEDURE/FUNCTION`
3. `ACTION` to ... whatever internal sections divide up within your module.

The helpful thing is that changing your taxonomy even after you've established another is very easy.  The only things that really change are the object headers, where the client_info, module and action are initially declared.  Some additional documentation on how to use [DBMS_APPLICATION_INFO](http://psoug.org/reference/dbms_applic_info.html) can be found at PSOUG.org, a good reference on how to manipulate `CLIENT_INFO`, `MODULE` and `ACTION` values.


## Completed Upgrade (2015)

The listed design description and other changes have been completed.  This section is a detailed discussion of the newly implemented changes.  Additional design considerations for functions overlooked.  Notably consider the size limits of the newly added parameter/property variables:

1. CLIENT_INFO:  64 Characters
1. MODULE:       48 Characters
1. ACTION:       32 Characters

The list of things to do:

1. Modify SQL calls to the `V$SESSION` DBA view as it is unnecessary because of the `DBMS_APPLICATION_INFO` package procedures.  All that is necessary is to call or set the appropriate `OUT` or `IN` typed parameter and its procedure.
1.  Add to the documentation a way to leverage this package for the logging of simple warnings in addition to general exception handling.