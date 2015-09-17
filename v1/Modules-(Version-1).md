**Note: The following is applicable to Enunciate 1.x. For Enunciate 2 modules, see [[Modules]].**

The work of Enunciate is divided into modules. Modules can be thought of as loosely coupled, loosely-interdependant extensions to the Enunciate engine. Each module has a specific set of work to perform. For example, the XML module generates the IDL and schemas for the API, the Java client module generates the Java client libraries, etc. Since each module has a specific set of work to do, each module has also a separate set of configuration options.

The modules that are to be included in the Enunciate mechanism are discovered at runtime using the [Java Service Loader](http://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html).

There is a "base" set of modules that you will likely always want enabled. The "base" set is designed to enable the largest number of Enunciate features with a minimal dependency footprint. There are other "optional" modules that can be enabled according to the additional features that need to be applied. When invoking Enunciate, you will need to remember to add the necessary optional modules to the Enunciate classpath. For more information, see [[invoking Enunciate|Executables (Version 1)]].

## Base Modules

module|description
------|-----------
[[c|Module C]]|Generates the C/C++ client libraries.
[[csharp|Module C Sharp]]|Generates the C# client libraries.
[[docs|Module Docs (Version 1)]]|Generates the API documentation.
[[java-client|Module Java Client]]|Generates the Java client libraries.
[[jaxws-ri|Module JAX WS RI]]|Generates support classes for deploying SOAP endpoints using [JAX-WS RI](https://jax-ws.java.net/).
[[jaxws-support|Module JAX WS Support]]|Generates the support files and classes necessary to support a JAX-WS application according to the [JAX-WS Specification](https://jax-ws.java.net/).
[[jersey|Module Jersey]]|Generates the support for deploying your endpoints according to the JAX-RS specification using [Jersey](https://jersey.java.net/).
[[obj-c|Module Obj C]]|Generates the Objective-C client libraries.
[[php|Module PHP]]|Generates the PHP client libraries.
[[xml|Module XML]]|Generates the XML Schemas and IDL files for the API.

## Optional Modules

module|description
------|-----------
[[amf|Module AMF]]|Builds the AMF endpoints (and ActionScript client libraries for Flex developers) used to access the API via [AMF](http://en.wikipedia.org/wiki/Action_Message_Format). It also compiles the configured Flex applications.
[[cxf|Module CXF]]|Support for using [CXF](http://cxf.apache.org/) as the SOAP and JAX-RS engine.
[[gwt|Module GWT]]|Support for [GWT](http://www.gwtproject.org/) client libraries and JSON overlays. It also compiles the configured GWT applications.
[[ruby|Module Ruby]]|Generates the Ruby client libraries.
[[spring-app|Module Spring App]]|Enables the API to run in a [Spring](http://spring.io/) container so as to be able to take advantage of things like dependency injection and AOP.
[[swagger|Module Swagger (Version 1)]]|Builds the [Swagger UI](http://swagger.io/) for the project.

For more information about how to write your own module, see [[Custom Modules]].
