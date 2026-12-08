**Note: The following is applicable to Enunciate 2. For Enunciate 1.x modules, see [[Modules (Version 1)]].**

# Modules

The work of Enunciate is divided into modules. Modules are loosely coupled, loosely-interdependant extensions to the Enunciate engine. Each module has a specific set of work to perform. For example, the IDL module generates the IDL and schemas for the API, the Java XML client module generates the Java XML client libraries, etc. Since each module has a specific set of work to do, each module has also a separate set of configuration options.

The modules that are to be included in the Enunciate mechanism are discovered at runtime using the [Java Service Loader](http://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html).

There is a set of "provider" modules that you will likely always want enabled. The "provider" modules each interpret and provide a model to the Enunciate engine on which the various other modules might depend in order to do their work. Each provider module defines its model based on the various specifications and libraries that define the model. For example, [JAXB](https://jaxb.java.net/) provides a specification that describes how Java objects are (de)serialized to/from XML. The [[JAXB Enunciate Module|Module JAXB]] uses the Java classes to provide an XML model to Enunciate. Other modules (e.g. [[C# XML|Module C Sharp XML]], [[Java XML|Module Java XML Client]], etc.) use the model provided by the JAXB module to generate code. You'll want to be thoughtful about disabling a provider module because it may have the side-effect of disabling depending modules.

To disable a module, set `disabled="true"` on the module configuration in the Enunciate configuration file, e.g.:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<enunciate
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="http://enunciate.webcohesion.com/schemas/enunciate-2.21.0.xsd">
  <modules>
    <gwt-json-overlay disabled="true"/>
  </modules>
</enunciate>
```

For more information about how to write your own module, see [[Custom Modules]].

#### Provider Modules

module|description|coordinates
------|-----------|-----------
[jaxb](Module-JAXB)|Provides the model for the JAXB API.|`com.webcohesion.enunciate:enunciate-jaxb`
[jackson](Module-Jackson)|Provides the model for the Jackson JSON API.|`com.webcohesion.enunciate:enunciate-jackson`
[jackson1](Module-Jackson-1)|~~Provides the model for the Jackson 1 JSON API.|`com.webcohesion.enunciate:enunciate-jackson1`~~ (Removed since Enunciate 2.16.)
[jaxws](Module-JAXWS)|Provides the model for the JAX-WS API.|`com.webcohesion.enunciate:enunciate-jaxws`
[jaxrs](Module-JAXRS)|Provides the model for the JAX-RS API.|`com.webcohesion.enunciate:enunciate-jaxrs`
[spring-web](Module-Spring-Web)|Provides the model for the Spring Web API.|`com.webcohesion.enunciate:enunciate-spring-web`

#### Non-Provider Modules

module|description|coordinates
------|-----------|-----------
[c-xml-client](Module-C-XML)|Generates the C/C++ XML client libraries.|`com.webcohesion.enunciate:enunciate-c-xml-client`
[csharp-xml-client](Module-C-Sharp-XML)|Generates the C# XML client libraries.|`com.webcohesion.enunciate:enunciate-csharp-xml-client`
[docs](Module-Docs)|Generates the API documentation.|`com.webcohesion.enunciate:enunciate-docs`
[java-xml-client](Module-Java-XML-Client)|Generates the Java XML client libraries.|`com.webcohesion.enunciate:enunciate-java-xml-client`
[java-json-client](Module-Java-JSON-Client)|Generates the Java JSON client libraries.|`com.webcohesion.enunciate:enunciate-java-json-client`
[javascript-client](Module-JS-Client)|The JavaScript client library for JSON.|`com.webcohesion.enunciate:enunciate-javascript-client`
[gwt-json-overlay](Module-GWT-JSON-Overlay)|Generates the GWT JSON Overlays.|`com.webcohesion.enunciate:enunciate-gwt-json-overlay`
[obj-c-xml-client](Module-Obj-C-XML)|**Removed in 2.20.0.** Generates the Objective-C XML client libraries.|`com.webcohesion.enunciate:enunciate-obj-c-xml-client`
[php-xml-client](Module-PHP-XML)|Generates the PHP XML client libraries.|`com.webcohesion.enunciate:enunciate-php-xml-client`
[php-json-client](Module-PHP-JSON)|Generates the PHP JSON client libraries.|`com.webcohesion.enunciate:enunciate-php-json-client`
[ruby-json-client](Module-Ruby-JSON)|Generates the Ruby JSON client libraries.|`com.webcohesion.enunciate:enunciate-ruby-json-client`
[idl](Module-IDL)|Generates the XML Schemas and IDL files for the API.|`com.webcohesion.enunciate:enunciate-idl`
[swagger](Module-Swagger)|Builds the [Swagger UI](http://swagger.io/) for the project.|`com.webcohesion.enunciate:enunciate-swagger`
