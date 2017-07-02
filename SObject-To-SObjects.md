## Example
```java
@isTest static void test_multi_split_success() {
    //Arrange
    SObjectMapper.initialize('Lead',
        new FieldMapping(
            //object mapping (case-sensitive)
            new Map<String, Set<String>>{
                'Account' => new Set<String>{'phone', 'company'},
                'Contact' => new Set<String>{'email', 'city'}
            },
            //field mapping (case-sensitive)
            new Map<String, String>{
                'company' => 'Name',
                'city' => 'MailingCity'
            }
        )
    );
    Lead lead = new Lead(
        Email = 'testlead@test.com',
        City = 'test address',
        Phone = '123-123-123',
        Company = 'Test Company'
    );
    //Act
    Map<String, sObject> result = SObjectMapper.mapObject(new SObjectResourceProvider(lead));
    Account account = (Account)result.get('Account');
    Contact contact = (Contact)result.get('Contact');
    //Assert
    system.assertEquals(lead.Company, account.Name);
    system.assertEquals(lead.Phone, account.Phone);
    system.assertEquals(lead.City, contact.MailingCity);
    system.assertEquals(lead.Email, contact.Email);
}
```