# Identifying objects

Developer should be able to pass the business object info to the source code generator in order for it to generate code.

Go does not support a way to provide metadata info to a struct or function, which could be used to identify an object to be a controller or an entity or an application service.

This information can be passed through struct tag like in `enocoding/xml` using xml.Name

Same can be used to generate controller and entity objects.
But this can't be used to generate the code for a service object as it will be an interface and default implementation is provide by "fx".

While generating code "fx" will assume the following

1. the entity and controller objects will have field of type fx.ObjConfig and the struct tag will pass the relevant object information. There will be 2 valid values "Entity" and "RestController".

2. service is defined as an interface and its name ends with Service. For eg. CartService, XxxService


`//example service</br>  
   type CartService {  
     //items is an entity  
     Items()  
   }  
`


