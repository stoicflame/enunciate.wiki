# Two JSON Sections

If Enunciate unexpectedly generates two "JSON" sections of your documentation, it's probably because you have both Jackson 1 and Jackson 2 on your classpath. You can remove the duplication by doing any of the following:

* Remove either Jackson 1 or Jackson 2 from your classpath.
* Disable the "jackson" module.
* Disable the "jackson1" module.
* Disable the "jackson2" module.

Here's how you might disable the "jackson" module using your Enunciate configuration file:

```xml
<enunciate>
  <modules>
    <jackson disabled="true"/>
  </modules>
</enunciate>
```
