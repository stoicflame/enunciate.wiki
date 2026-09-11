**Note: The Objective C XML module was removed in Enunciate 2.20.0 and is no longer available. The documentation below is retained for reference by projects still on 2.19.0 or earlier.**

# Objective C XML Module

The Objective C XML module generates Objective C data structures and (de)serialization functions that can be used in conjunction with [libxml2](http://xmlsoft.org/) to (de)serialize the resources as they are represented as XML data.

## Configuration

The Objective C XML module is configured with the `obj-c-xml` element under the `modules` element of the enunciate configuration file. The following attributes are supported on the `obj-c-xml` element:

attribute|description
---------|-----------
`slug`|This is the name by which the file will be identified (producing [label].m and [label].h). By default the slug is the same as the Enunciate project slug.
`enumConstantNamePattern`|The "enumConstantNamePattern" attribute defines the [format string](http://docs.oracle.com/javase/6/docs/api/java/util/Formatter.html#syntax) for converting an enum constant name to a unique c-style constant name. The arguments passed to the format string are: (1) the project label (2) the namespace id of the type definition (3) the name of the type definition (4) the NOT decapitalized annotation-specified client name of the type declaration (5) the decapitalized annotation-specified client name of the type declaration (6) the NOT-decapitalized simple name of the type declaration (7) the decapitalized simple name of the type declaration (8) the package name (9) the annotation-specified client name of the enum contant (10) the simple name of the enum constant. All tokens will be "scrubbed" by replacing any non-word character with the "_" character. The default value for this pattern is `%1$S_%2$S_%3$S_%9$S`.
`typeDefinitionNamePattern`|The "typeDefinitionNamePattern" attribute defines the [format string](http://docs.oracle.com/javase/6/docs/api/java/util/Formatter.html#syntax) for converting an type definition name to a unique c-style name. The arguments passed to the format string are: (1) the project label (2) the namespace id of the type definition (3) the name of the type definition (4) the NOT decapitalized annotation-specified client name of the type declaration (5) the decapitalized annotation-specified client name of the type declaration (6) the NOT-decapitalized simple name of the type declaration (7) the decapitalized simple name of the type declaration (8) the package name. All tokens will be "scrubbed" by replacing any non-word character with the "_" character. The default value for this pattern is "%1$s_%2$s_%3$s".
`separateCommonCode`|The 'separateCommonCode' attribute tells Enunciate to keep the code that is common to all Enunciate-generated projects separate from the code that is generated specifically for this project. Default: true.

### Elements

The `obj-c-xml` element supports the following child elements:

#### `facets`

Facet configuration for the module. See [[Facets]].
