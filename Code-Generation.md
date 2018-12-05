# Identifying objects

Developer should be able to pass the business object info to the source code generator in order for it to generate code.

Go does not support a way to provide metadata info to a struct or function, which could be used to identify an object to be a controller or an entity or an application service.

Looking at > enocoding/xml might be a way to achieve this