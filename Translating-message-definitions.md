# Translating basic type definitions
GIDL translates basic types as follows:

GIDL    |SBE     |Thrift |ProtoBuf                |FlatBuffers |Capnp   |Comment
--------|--------|-------|------------------------|------------|--------|----
bool    |(bit)set|bool   |bool                    |bool        |Bool    |like Java boolean
char    |char    |-      |-                       |-           |-       |Signed 8-bit char
sint8   |int8    |byte   |-                       |byte        |Int8    |Signed
sint16  |int16   |i16    |-                       |short       |Int16   |Signed
sint32  |int32   |i32    |sint32, sfixed32, int32 |int         |Int32   |Signed
sint64  |int64   |i64    |sint64, sfixed64, int64 |long        |Int64   |Signed
uint8   |uint8   |-      |-                       |ubyte       |UInt8   |Unsigned
uint16  |uint16  |-      |-                       |ushort      |UInt16  |Unsigned
uint32  |uint32  |-      |uint32, fixed32         |uint        |UInt32  |Unsigned
uint64  |uint64  |-      |uint64, fixed64         |ulong       |UInt64  |Unsigned
float32 |float   |-      |float                   |float       |Float32 |like Java float
float64 |double  |double |double                  |double      |Float64 |like Java double
void    |-       |void   |void                    |-           |Void    |like Java void (no type)

# Translating string/blob types
GIDL translates string/blob types as follows:

GIDL    |SBE     |Thrift |ProtoBuf |FlatBuffers |Capnp   |Comment
--------|--------|-------|---------|------------|--------|----
data    |data    |binary |bytes    |-           |Data    |Binary blob, sequence of bytes
string  |-       |string |string   |string      |Text    |Blob with character encoding (e.g. UTF-8)


# Translating complex type definitions
GIDL translates complex types as follows:

GIDL   |SBE       |Thrift    |ProtoBuf |FlatBuffers |Capnp   |Comment
-------|----------|----------|---------|------------|--------|------------------------
struct |composite |-         |-        |struct      |group   |set of fields that are encapsulated
enum   |enum      |enum      |enum     |enum        |enum    |wow, the only concept present in all IDLs
map    |-         |map       |map      |-           |-       |like Java Map
list   |group     |list      |repeated |vector      |List(T) |like Java List
union  |-         |union     |oneof    |union       |union   |like C union (alternative space)
typedef|type      |typedef   |-        |-           |using   |Renaming primitive types

The following type concepts were introduced with programming language support or tool support in mind, not focusing on the messaging aspect.
Therefore, they are simplified using the messaging focus only:
- Apache Thrift: "set" is simplified using "list".
- Apache Thrift: "exception" is simplified using "struct" combined with "string".
- Google FlatBuffers: "root_type" is ignored.
- SBE: "field" serves to identify fixed size fields of a message, this is done with a "length" attribute in GIDL.

Constants are not supported, they are replaced by the referenced literal. The reason for this is that you don't transport constants over the wire if you want an efficient messaging protocol.

Also, objects references (basically pointers) are not supported in GIDL, because they imply specialized application logic to access the pointed-to objects later on.

# Translating message definitions
GIDL translates message definitions as follows:

GIDL      |SBE               |Thrift    |ProtoBuf    |FlatBuffers     |Capnp         |Comment
----------|------------------|----------|------------|----------------|--------------|-----------------
message   |message           |struct    |message     |table           |struct        |encapsulates one transmitted message