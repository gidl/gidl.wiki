# What happens without services definitions
There are two different approaches how to construct remote services:
  1. unique file IDs, in combination with struct/message/table names
  2. service definitions

Both approaches can be applied - but building bidirectional remote services is more difficult without service definitions:
  * Bidirectional service methods consist of both request messages and response messages. To clarify which two messages form the service together, one might add the suffixes "Request" and/or "Response" to both messages forming one service.
  * Services with many different methods (e.g. an API) are difficult to define, especially when the request message type is the same for some methods.
  * One way to fix this is to split these service methods into different files. Thus, the unique file IDs are used to show which service method is meant. This way, the request message names can be the same, but their definitions are in effect the same. this leads to code redundancy and violates the DRY principle.
  * Another way to fix this is to duplicate the request messages in the same file, giving them different message names. This again leads to code redundancy and violates the DRY principle.

The missing "service" concept in  SBE and FlatBuffers is inconvenient currently, but it is always possible to add a "service" concept later on.
This will improve readability, maintainability, clarity and usability. It is clear that this is not a performance argument, but a software engineering argument solely.

# How GIDL emulates services in SBE and FlatBuffers
Translation from GIDL:
- The suffixes "Request" and/or "Response" are added to the service method name to assemble the two message names for both messages forming this service method.

Translation to GIDL:
  1. Read all message names
  2. Detect if two message names are identical, except for a suffix "Request" and "Response"
  3. These two messages are combined into one bidirectional service