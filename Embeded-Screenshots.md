## How the feature works:

The WDIO BaseReporter included detailed information on the WDIO Commands executed for each test.  This reporter parses the list of commands for any with ```"type":"screenshot"```.  This is an indication that WDIO has asked the browser to capture a screenshot.  