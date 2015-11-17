##DBMS_APPLICATION_INFO

It may be useful to familiarize yourself with this package as it offers access to enhanced features of the 2.0 release of the ora-exception-handler program.

**READ_CLIENT_INFO**
   `dbms_application_info.read_client_info(client_info OUT VARCHAR2(64));`

**SET_CLIENT_INFO**
   `dbms_application_info.set_client_info(client_info IN VARCHAR2(64));`

**READ_MODULE**
   `dbms_application_info.read_module(module_name OUT VARCHAR2(48),
       action_name OUT VARCHAR2(32));`

**SET_MODULE**
   `dbms_application_info.set_module(module_name IN VARCHAR2(48),
      action_name IN VARCHAR2(32));`

**READ_ACTION**
   `dbms_application_info.set_action(action_name OUT VARCHAR2(32));`

**SET_ACTION**
   `dbms_application_info.set_action(action_name IN VARCHAR2(32));`


> Keep note that these fields have specific size limits.  You can put anything in these values and they are persistent until you change them again.  I have found this a helpful property for storing code segment properties so that when the exception handler needs to gather information about the current stack, it can also fish out the last known "application info" properties.


