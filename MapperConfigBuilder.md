Provide object mapping via: 
```java
addObjectMapping(String objectName, List<String> listToAdd);
addObjectMapping(String objectName, String wildcard);

```
Provide field mapping via: 
```java
addFieldMapping(String source, FieldMappingRule rule);
addFieldMapping(String objectName, String destination);
addFieldMapping(Map<String, FieldMappingRule> fieldMappingMap);
addFieldMapping(Map<String, String> fieldMappingMap);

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