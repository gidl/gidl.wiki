Most of the source code around messaging is about **reading** and **writing** to the messages. These messages can be seen as the pattern "Data transfer objects" (DTOs): see for example http://martinfowler.com/eaaCatalog/dataTransferObject.html

For an easy migration of the Java source code, it would be very convenient to use Java **interfaces for DTO access**. Therefore, I suggest to add a "Java interface" directive into these IDLs for each message/struct/table.

As a consequence, the access methods to the DTOs must use the same method names. Unfortunately, SBE and FlatBuffers do not use **get** and **set** as method prefixes for the methods. Therefore, I suggest to add a command line tool option to generate the standard getter/setter method names.