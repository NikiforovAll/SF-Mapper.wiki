Provide object mapping via: 
```java
public MapperConfigBuilder addObjectMapping(String objectName, List<String> listToAdd);
public MapperConfigBuilder addObjectMapping(String objectName, String wildcard);

```
Provide field mapping via: 
```java
public MapperConfigBuilder addFieldMapping(String source, FieldMappingRule rule);
public MapperConfigBuilder addFieldMapping(String objectName, String destination);
public MapperConfigBuilder addFieldMapping(Map<String, FieldMappingRule> fieldMappingMap);
public MapperConfigBuilder addFieldMapping(Map<String, String> fieldMappingMap);

```
Usage: 
```java
SObjectMapper.initialize(
    new MapperConfigBuilder('<scheme-name>')
);
//To check that config is set up: 
//public static Boolean isInitialized('<scheme-name>')
```


Please see: [code](https://github.com/NikiforovAll/SF-Mapper/blob/master/src/classes/MapperConfigBuilder.cls)