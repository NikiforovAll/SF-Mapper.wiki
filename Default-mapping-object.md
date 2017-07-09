## Example
You can provide default mapping object via *addObjectMapping('objectName', '*')* methid or implement *getDefaultMappingObject* method in your own implementation. 
```java
@isTest static void test_multi_split_from_config_builder_json_success() {
    //Arrange
    SObjectMapper.initialize(
        new MapperConfigBuilder('scheme-name')
            .addObjectMapping('Account', '*')
    );
    
    Map<String, String> leadJson = new Map<String, String>{
        'Phone' => '123-123-123',
        'NumberOfEmployees' => '3'
    };
    //Act
    Account account = (Account) = SObjectMapper.mapSingleObject(
        new JsonResourceProvider(JSON.serialize(leadJson), 'scheme-name')
    );
    //Assert
    system.assertEquals(leadJson.get('Phone'), account.Phone);
    system.assertEquals(Integer.valueOf(leadJson.get('NumberOfEmployees')), account.NumberOfEmployees);
}
```