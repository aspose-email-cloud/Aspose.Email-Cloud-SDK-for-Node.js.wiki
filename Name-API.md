Name API supports:
- Person's gender detection ([aiNameGenderize](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#AiNameGenderize))
- Format name ([aiNameFormat](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#AiNameFormat))
- Compare names ([aiNameMatch](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#AiNameMatch))
- Expand name into list of possible alternatives ([aiNameExpand](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#AiNameExpand))
- Complete name ([aiNameComplete](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#AiNameComplete))
- Parse out a person's name from an email address ([aiNameParseEmailAddress](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#AiNameParseEmailAddress))
- Parse name to components ([aiNameParse](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#AiNameParse))

See examples below:
- Detect a person's gender by name
```typescript
var result = await api.aiNameGenderize(
    new requests.AiNameGenderizeRequest('John Cane'));
//The result contains a list of hypothesis about a person's gender.
//All hypothesis include score, so you can use the most scored version,
//which will be the first in a list:
console.log(result.body.value[0].gender); //prints 'Male'
```
- Format person's name using defined format
```typescript
var result = await api.aiNameFormat(new requests.AiNameFormatRequest(
    'Mr. John Michael Cane', undefined, undefined, undefined, undefined, '%t%L%f%m'));
console.log(result.body.name); //prints 'Mr. Cane J. M.'
```
- Compare the names to find out if they belong to the same person or not
```typescript
var first = 'John Michael Cane';
var second = 'Cane J.';
var result = await api.aiNameMatch(new requests.AiNameMatchRequest(
    first, second));
console.log(result.body.similarity > 0.5); //prints 'true', names look similar
```
- Expand a person's name into a list of possible alternatives
```typescript
var result = await api.aiNameExpand(new requests.AiNameExpandRequest(
    'Smith Bobby'));
var names = result.body.names
    .map(weighted => weighted.name)
    .forEach(name => console.log(name)); //prints 'Mr. Smith', 'B. Smith', etc.
```
- Get k most probable names for given starting characters

```typescript
var prefix = 'Dav';
var result = await api.aiNameComplete(new requests.AiNameCompleteRequest(
    prefix));
var names = result.body.names
    .map(weighted => prefix + weighted.name)
    .forEach(name => console.log(name)); //prints 'David', 'Dave', 'Davis', etc.
```
- Parse out a person's name from an email address

```typescript
var result = await api.aiNameParseEmailAddress(
    new requests.AiNameParseEmailAddressRequest(
        'john-cane@gmail.com'));
var extractedValues = result.body.value
    .map(extracted => extracted.name)
    .reduce((accumulator, value) => accumulator.concat(value));
var givenName = extractedValues.find(extracted => extracted.category == 'GivenName');
var surname = extractedValues.find(extracted => extracted.category == 'Surname');
console.log(givenName.value); // 'John'
console.log(surname.value); // 'Cane'
```