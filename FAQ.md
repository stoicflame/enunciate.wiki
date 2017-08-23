# FAQ

## Project Setup

* [[Why isn't the documentation in my JavaDoc comments getting picked up by Enunciate?|Discovering Source Files]]
* [[How do I tell Enunciate where my application is deployed so it generates correct documentation?|Application Configuration]]
* [[How do I tell Enunciate to ignore or exclude classes? How do I tell Enunciate to explicitly include classes?|Excluding Including Classes]]
* [[Why does the documentation say my result type is "unknown," "custom,", or "object"?|Custom Output Type]]
* [[How do I apply Enunciate to a multi-module project? How do I use classes that were built in a different module/project?|Multi Module Projects]]
* [[I've got a WSDL I need to conform to. Does Enunciate support contract-first development?|Contract First Development]]
* [[How do I use Maven to deploy an Enunciate-generated client-side artifact?|Maven Client Side Artifacts]]
* [[What's up with the "Java compiler has crashed" error?|Java Compiler Crash]]
* [[Why do I have two "JSON" sections in my generated documentation?|Two JSON Sections]]
* [[How do I tell Enunciate that JSON dates are serialized as strings and not numbers?|JSON Date Formatting]]
* [[Why won't Enunciate "see" my annotations/JavaDoc on my properties?|Property Visibility]]
* [How do I disable Enunciate's noisy warnings?](https://github.com/stoicflame/enunciate/issues/602)

## Customization

* [[How do I exclude certain aspects of my API from the generated documentation?|Facets]]
* [[What annotations are available to provide Enunciate additional information about how to document my API?|Enunciate Specific Annotations]]
* [[How do I apply a custom skin to the generated documenation?|Custom Skin]]
* [[Is there a directory of custom themes?|Custom Themes]]
* [[How do I customize my namespace prefixes?|Custom Namespace Prefixes]]
* [[How do I customize the file names of the generated WSDL and schema files?|Custom XML File Names]]

## Client-Side

* [[How do I do HTTP Auth/set cookies/set proxy with the generated client code?|Using Client Side]]
* [Perl?](https://github.com/stoicflame/enunciate/issues/63)

## Integration

* [[Does Enunciate Integrate with Lombok?|Lombok]]
* [[What if I'm not using JAX-RS or Spring? Can I still leverage Enunciate's documentation capabilities?|No JAX]]
* [[Can I use Enunciate to generate documentation from non-Java source code?|Non Java Projects]]

## Enunciate 1.x

(The following questions are only applicable to Enunciate 1.x, and not to Enunciate 2.)

* [[I just want Enunciate to generate the documentation. I don't want Enunciate to compile and build the project.|Documentation Only]]
* [[How do I avoid the OutOfMemoryError when compiling GWT?|OutOfMemoryError and GWT]]
* [[How do I disable the Enunciate warnings?|Disabling Warnings]]
* [[Why does Enunciate think a list is a custom element?|Lists And JAX RS]]
* [[How do I apply my own Spring configuration?|Custom Spring Configuration]]
* [[How do I integrate with an existing web app?|Web App Integration]]
* [[How do I secure my Web services?|Securing Web Services]]
* [[How is the lifecycle of JAX-RS endpoint beans defined?|JAX RS Lifecycle]]
