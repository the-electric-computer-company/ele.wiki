## protocol buffers vs flatbuffers

### Protocol buffers:
- \+ are smaller in serialized form
- \- must be parsed before being used
- \+ have broader support

Protocol buffers take up less space than flatbuffers in their serialized form, which makes them ideal for network transport.

### Flatbuffers
- \- are larger in serialized form
- \+ are usable directly
- \- are newer and seem to support fewer languages

Flatbuffers are ideal for storage on disk, since we can mmap flatbuffers and use their data directly, without needing to parse/deserialize them.

However, parsing and allocation is expensive, so it might be worth considering if we shouldn't just switch to using flatbuffers throughout, even for network messages.