# Class Diagrams for this Client API Library #




---

## Main Classes ##

The five main classes for this library and their relationships are shown in the following diagram:

![http://mikespub.net/fgcp_call_yuml.png](http://mikespub.net/fgcp_call_yuml.png)


---

## FGCP Client Classes ##

The FGCP Client classes are described in more detail in the  [Client Methods](ClientMethods).


---

## FGCP Resource Classes ##

The FGCP Resource classes are described in more detail in the
[Resource Actions](ResourceActions).


---

## FGCP Command Class ##

The FGCP Command class is described in more detail in the
[API Commands](APICommands).


---

## FGCP Connection Class ##

The FGCP Connection class determines which FGCP Server class to use for its connection based on the **region** parameter:

![http://mikespub.net/fgcp_conn_yuml.png](http://mikespub.net/fgcp_conn_yuml.png)

The FGCP Server classes are described in more detail in the [Test Server](TestServer) and [Relay Server](RelayServer). For special purposes, you may also specify your own connection via the **set\_conn()** method, as long as it is compatible with the httplib.HTTPConnection interface.


---

## FGCP Response Class ##

The FGCP Response class contains the answer from the FGCP Server class, and it is returned by the **do\_action()** method of the FGCP Connection class.

It has at least a **responseStatus** and **responseMessage** attribute, and may include one or more FGCP Resource class instances as well, depending on the API Command that was issued:

![http://mikespub.net/fgcp_response_yuml.png](http://mikespub.net/fgcp_response_yuml.png)