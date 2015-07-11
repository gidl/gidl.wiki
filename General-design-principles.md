# XML schema for easy extension
GIDL uses XML because:
- XML is easy to extend, unknown elements are ignored.
- XML is widely understood.
- XML is supported in most programming languages, so translators can be written in different languages.
- XML eases modeling tool integration.
- For the purpose of translating between IDLs, the weak performance of XML is a non-issue.

# Selection of supported IDLs
These criteria are used to select supported messaging frameworks:
- Must use IDLs; this is not the case for schema-less message encodings like CBOR, BSON, etc.
- Wide adoption preferred
- Must generates target code from IDL
- Java must be a main target
- Communication must be at least as fast as Apache Thrift or Google ProtoBuf: not the case for REST/JSON, XML, SOAP etc.