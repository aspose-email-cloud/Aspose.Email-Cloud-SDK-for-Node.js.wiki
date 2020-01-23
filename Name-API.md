Name API supports:
- Person's gender detection ([AiNameGenderize](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#AiNameGenderize))
- Format name ([AiNameFormat](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#AiNameFormat))
- Compare names ([AiNameMatch](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#AiNameMatch))
- Expand name into list of possible alternatives ([AiNameExpand](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#AiNameExpand))
- Complete name ([AiNameComplete](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#AiNameComplete))
- Parse out a person's name from an email address ([AiNameParseEmailAddress](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#AiNameParseEmailAddress))
- Parse name to components ([AiNameParse](https://github.com/aspose-email-cloud/aspose-email-cloud-dotnet/blob/master/docs/EmailApi.md#AiNameParse))

See examples below:
- Detect a person's gender by name
```csharp
var name = "John Cane";
var result = await emailApi.AiNameGenderizeAsync(
    new AiNameGenderizeRequest(name));
// the result contains a list of hypothesis about a person's gender.
// all hypothesis include score, so you can use the most scored version,
// which will be the first in a list:
System.Console.WriteLine(result.Value.First().Gender); //prints "Male"
```
- Format person's name using defined format
```csharp
var result = await emailApi.AiNameFormatAsync(
    new AiNameFormatRequest(
        "Mr. John Michael Cane",
        format:"%t%L%f%m"));
System.Console.WriteLine(result.Name); //prints "Mr. Cane J. M."
```
- Compare the names to find out if they belong to the same person or not
```csharp
const string first = "John Michael Cane";
const string second = "Cane J.";
var result = await emailApi.AiNameMatchAsync(
    new AiNameMatchRequest(first, second));
System.Console.WriteLine(result.Similarity > 0.5); //prints "true", names look similar
```
- Expand a person's name into a list of possible alternatives
```csharp
const string name = "Smith Bobby";
var result = await emailApi.AiNameExpandAsync(
    new AiNameExpandRequest(name));
var expandedNames = result
    .Names
    .Select(weightedName => weightedName.Name)
    .ToList();
foreach(var expandedName in expandedNames)
{
    System.Console.WriteLine(expandedName); //prints "Mr. Smith", "B. Smith", etc.
}
```
- Get k most probable names for given starting characters

```csharp
const string prefix = "Dav";
var result = await emailApi.AiNameCompleteAsync(
    new AiNameCompleteRequest(prefix));
var names = result.Names
    .Select(weightedName => $"{prefix}{weightedName.Name}")
    .ToList();
foreach(var name in names)
{
    System.Console.WriteLine(name); //prints "David", "Dave", "Davis", etc.
}
```
- Parse out a person's name from an email address

```csharp
const string address = "john-cane@gmail.com";
var result = await emailApi.AiNameParseEmailAddressAsync(
    new AiNameParseEmailAddressRequest(address));
var extractedValues = result.Value
    .SelectMany(value => value.Name)
    .ToList();
var givenName = extractedValues.First(value => value.Category == "GivenName");
var surName = extractedValues.First(value => value.Category == "Surname");

System.Console.WriteLine(givenName.Value); // "John"
System.Console.WriteLine(surName.Value); // "Cane"
```