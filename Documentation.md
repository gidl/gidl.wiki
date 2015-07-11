# Migrate to low-latency communication conveniently
GIDL **translates between the Interface Definition Languages (IDLs)** of the following messaging frameworks:
- Simple Binary Encoding (SBE)
- Apache Thrift
- Google FlatBuffers
- Google Protocol Buffers (ProtoBuf)
- Cap'n Proto (capnp)

GIDL uses XML because:
- XML is easy to extend, unknown elements are ignored.
- XML is widely understood.
- XML is supported in most programming languages, so translators can be written in different languages.
- XML eases modeling tool integration.
- For the purpose of translating between IDLs, the weak performance of XML is a non-issue.

GIDL serves several purposes:
- simplifies migration between the four messaging frameworks
- enables modeling tool integration
- allows easy performance comparisons between the messaging frameworks

# Documentation

[Translating messaging definitions](Translating messaging definitions)

[Translating service definitions](Translating service definitions)

[Workarounds for missing service definitions](Workarounds for missing service definitions)
