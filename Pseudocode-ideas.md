```java
String command, commandArgs = arguments

class = CommandDefinitionService.find(pkg, command)
instance = CDS.instance(class)
fill = OptionService.fill(instance, arguments)

OptionService.fill(instance, arguments)
    List<OptionDefinition> options = FieldUtils.find(instance, OptionDefinition.class)
    options.stream().forEach(o -> fill(o, arguments))
    
```
