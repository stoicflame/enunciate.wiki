**Note: The following is applicable to Enunciate 1.x. For Enunciate 2 artifacts, see [[Artifacts]].**


# Artifacts

When the Enunciate engine is invoked, it generates a set of artifacts. The following is a list of known artifacts that Enunciate generates. Each artifact is associated with a module that makes the artifacts available. Note that if the module is disabled, the associated artifacts will not be available.

artifact id|module|description
-----------|------|-----------
`docs`|[[docs|Module Docs]]|The directory that contains the generated API documentation.
`java.client.library`|[[java-client|Module Java Client]]|The Java client library.
`java.json.client.library`|[[java-client|Module Java Client]]|The Java client library for JSON.
`c.client.library`|[[c|Module C]]|The C/C++ client library.
`objc.client.library`|[[obj-c|Module Obj C]]|The Objective C client library.
`ruby.client.library`|[[ruby|Module Ruby]]|The Ruby client library.
`csharp.client.library`|[[csharp|Module C Sharp]]||The C# client library.
`php.client.library`|[[php|Module PHP]]|The PHP client library.
`gwt.client.jar`|[[gwt|Module GWT]]|The gwt client-side jar.
`as3.client.library`|[[amf|Module AMF]]|The ActionScript 3 client library.
`as3.client.library`|[[swagger|Module Swagger]]|The Swagger documentation.
`[nsprefix].wsdl`|[[xml|Module XML]]|The WSDL file for the namespace identified by the prefix [nsprefix].
`[nsprefix].xsd`|[[xml|Module XML]]|The XML-Schema file for the namespace identified by the prefix [nsprefix].
`application.wadl`|[[xml|Module XML]]|The WADL descriptor for the application.
`war.file`|(core)|The fully-documented, fully functional war file.
