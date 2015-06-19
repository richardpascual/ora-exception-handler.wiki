This is one of the developer tools that are commonly used by my projects. It is a universal error handling package script which can be called from any block of Oracle PL/SQL code.

## Introduction ##
In need of a generic tool for accurately debugging and exception handling? The ora-exception-handler package may be of use to you. Download the scripts and install them in the order indicated by the installation instructions that follow.

## Installation ##
To make this work, you will need to have a custom table space defined and a few privileged user accounts set up on your Oracle installation.

## Implementation ##
The simplest implementation is to call the package in an exception block within your PL/SQL code. The only relevant procedure in this package is "handle" which can be called with or without additional parameters in named notation.

    DECLARE
        ...your pl/sql declarations here
    BEGIN
        ...your pl/sql code here
    EXCEPTION
        WHEN OTHERS then
            err.handle;
    END;

That's it. Very simple. The default behavior is to pass error data into the ERRLOG table so querying the errlog table will reveal the exception output received from the database.

## License ##

*Creative Commons Attribution-ShareAlike 4.0 International License* 

[License Details for this Wiki Document:](http://creativecommons.org/licenses/by-sa/4.0/)<br />
![Creative Commons License](https://i.creativecommons.org/l/by-sa/4.0/88x31.png)<br /><br />
<span xmlns:dct="http://purl.org/dc/terms/" property="dct:title">ora-exception-handler documentation</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="https://github.com/richardpascual" property="cc:attributionName" rel="cc:attributionURL">Richard Pascual</a> 
is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.<br /><br />
Based on a work at <a xmlns:dct="http://purl.org/dc/terms/" href="https://github.com/richardpascual/ora-exception-handler/wiki" rel="dct:source">https://github.com/richardpascual/ora-exception-handler/wiki</a>.


