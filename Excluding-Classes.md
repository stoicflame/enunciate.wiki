# Excluding Classes

Sometimes you create classes that should not be included in the API doucmentation.

You can do this using any of the following methods:

### Facets

See [[Facets]] for more information.

### Configuration

You can exclude classes using the `api-classes` configuration element:

```xml
<enunciate ...>
  ...
  <api-classes>
    <exclude pattern="com.mycompany.hide.**"/>
    <exclude pattern="com.mycompany.api.MyClass"/>
  </api-classes>
  ...
</enunciate>
```

### Annotations

You can annotate your class with `@javax.xml.bind.annotation.XmlTransient` or `@org.codehaus.enunciate.XmlTransient`.

For example:

```java
@org.codehaus.enunciate.XmlTransient
public class FileUtils {

  //this is not a valid JAXB class because
  //it has a private constructor.
  private FileUtils() {
  }

  public static copyDir(File dir, File dest) {
    //implementation...
  }
}
```
