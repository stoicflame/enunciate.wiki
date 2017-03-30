# Annotation Visibility

Enunciate looks for annotations (including [[Enunciate Specific Annotations]]) on the code elements
that are to be used by the underlying runtime implementation.

Enunciate users often get confused[1][2][3][4][5][6] when Enunciate doesn't pick up their annotations
that are being applied to an irrelevant code element. Consider the following class:

```java
public class Person {

  @Size(max=50, min=2)
  private String name;

  public String getName() {
    return this.name;
  }

  public void setName(String name) {
    this.name = name;
  }
}
```

In the case above, the `@Size` annotation might be honored by the validation engine,
but Enunciate probably won't be able to "see" it because the annotation is applied
to the _field_, but the _property_ (getter) is the element that will be used by the
serialization engine (e.g. Jackson, JAXB) to serialize the instance.

In such a case, the annotation either needs to be moved to the property (getter or setter),
or the serialization engine needs to be told to use the field. This can be done by
applying the relevant serialization annotation (e.g. `@JsonProperty`, `@XmlElement`) or
by applying a more global annotation (e.g. `@JsonAutoDetect`, `@XmlAccessorType`).

[1]: https://github.com/stoicflame/enunciate/issues/281
[2]: https://github.com/stoicflame/enunciate/issues/317
[3]: https://github.com/stoicflame/enunciate/issues/367
[4]: https://github.com/stoicflame/enunciate/issues/395
[5]: https://github.com/stoicflame/enunciate/issues/431
[6]: https://github.com/stoicflame/enunciate/issues/578
