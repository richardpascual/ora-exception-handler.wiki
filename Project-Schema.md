## Schema Design

![Table ERRLOG](http://i.imgur.com/Sx9tzTL.png)

![Table ERRMORE](http://i.imgur.com/36XQ74q.png)

As a last minute update, the `errmore` table should also have another clob typed column named `FULL STACK`.

## Expanded Schema Detail

After working with a DBA, I uncovered a way to access other commands manually through my ddl script.  These commands, among their many features, includes the ability to specify storage parameters, which is important for when you are handling data that has the capacity of a CLOB datatype.  

You definitely need to consider if you want your clob data stored inline with the rest of your data.  This is one way to do this:  have your DBA set up a separate tablespace just for LOB datatype data.  Specify in the schema install script that you want your clob column data stored in the alternate tablespace.  Below is a revised version of the schema creation script to show how this is done.


>` Prompt drop TABLE ERRMORE;
>    ALTER TABLE ERRMORE`


 ````DROP PRIMARY KEY CASCADE;````

````DROP TABLE ERRMORE CASCADE CONSTRAINTS;````

````Prompt Table ERRMORE;````
````--````
````-- ERRMORE  (Table) ````
````--````
````--  Dependencies: ````
````--   ERRLOG (Table)````
````--````
````--   Row count:2````
````CREATE TABLE ERRMORE````
````(````
  ````ERRINFO_ID      INTEGER,````
  ````ERRLOG_ID       INTEGER,````
  ````STACK           VARCHAR2(4000 BYTE),````
  ````BACKTRACE       VARCHAR2(4000 BYTE),````
  ````FULL_STACK      CLOB,````
  ````FULL_BACKTRACE  CLOB````
````)````
````LOB (FULL_STACK) STORE AS (````
  ````TABLESPACE LOB_DATA````
  ````ENABLE       STORAGE IN ROW````
  ````CHUNK       16384````
  ````RETENTION````
  ````NOCACHE````
  ````LOGGING````
      ````STORAGE    (````
                  ````INITIAL          80K````
                  ````NEXT             1M````
                  ````MINEXTENTS       1````
                  ````MAXEXTENTS       UNLIMITED````
                  ````PCTINCREASE      0````
                  ````BUFFER_POOL      DEFAULT````
                  ````FLASH_CACHE      DEFAULT````
                  ````CELL_FLASH_CACHE DEFAULT````
                 ````))````
````LOB (FULL_BACKTRACE) STORE AS (````
  ````TABLESPACE LOB_DATA````
  ````ENABLE       STORAGE IN ROW````
  ````CHUNK       16384````
  ````RETENTION````
  ````NOCACHE````
  ````LOGGING````
      ````STORAGE    (````
                  ````INITIAL          80K````
                  ````NEXT             1M````
                  ````MINEXTENTS       1````
                  ````MAXEXTENTS       UNLIMITED````
                  ````PCTINCREASE      0````
                  ````BUFFER_POOL      DEFAULT````
                  ````FLASH_CACHE      DEFAULT````
                  ````CELL_FLASH_CACHE DEFAULT````
                 ````))````
````TABLESPACE SUPPORT_DATA````
````RESULT_CACHE (MODE DEFAULT)````
````PCTUSED    0````
````PCTFREE    10````
````INITRANS   1````
````MAXTRANS   255````
````STORAGE    (````
            ````INITIAL          80K````
            ````NEXT             1M````
            ````MINEXTENTS       1````
            ````MAXEXTENTS       UNLIMITED````
            ````PCTINCREASE      0````
            ````BUFFER_POOL      DEFAULT````
            ````FLASH_CACHE      DEFAULT````
            ````CELL_FLASH_CACHE DEFAULT````
           ````)````
````LOGGING ````
````NOCOMPRESS ````
````NOCACHE````
````NOPARALLEL````
````MONITORING;````


Note that not all the parameters need to be defined, especially if you do not know what their effects might be.  Anything left out of the parameter list falls back to the system defaults, which are adequate for most situations (and can be changed later anyways if it is an issue).  

Note the declaration of two different tablespaces: `SUPPORT_DATA` (for the main tables) and `LOB_DATA` (for the CLOB typed fields).  The creation of a SUPPORT tablespace is based on the notion that error and exception reporting should be separate from the resources (storage) of the schema it supports.  The total resources should be small, anyways unless you plan to keep a running history of exceptions handled over time.

