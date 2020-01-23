Use [AiBcrParseStorage](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/docs/EmailApi.md#aibcrparsestorage)/[AiBcrParseStorageAsync](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/docs/EmailApi.md#aibcrparsestorageasync) methods to recognize VCard from image located on storage:
```csharp
// Upload a business card image to storage
var storageName = "First Storage"; //Your storage name
var imageFileName = "someFileName.png"; //Supports different image formats: PNG, JPEG, BMP, TIFF, GIF, etc.
using (var stream = File.OpenRead("some/business/card/image/file/on/disk"))
{
    await emailApi.UploadFileAsync(new UploadFileRequest(imageFileName, stream, storageName));
}

var outFolder = "some/folder/on/storage"; //Business card recognition results will be saved here
await emailApi.CreateFolderAsync(new CreateFolderRequest(outFolder, storageName));
// Call business card recognition action
var result = await emailApi.AiBcrParseStorageAsync(new AiBcrParseStorageRequest(
    new AiBcrParseStorageRq(null,
        new List<AiBcrImageStorageFile> //We can process multiple images in one 
            {new AiBcrImageStorageFile(
                true, //Flag isSingle determines that image contains single VCard or more.
                      //Only single VCard on image variant is supported in current version.
                new StorageFileLocation(storageName, string.Empty, imageFileName))},
        new StorageFolderLocation(storageName, outFolder))));
// Get file name from a recognition result
var contactFile = result.Value.First(); //result.Value can contain multiple files, if we sent multicard images or multiple images

// You can download the VCard file, which produced by the recognition method ...
using (var contactFileStream = await emailApi.DownloadFileAsync(new DownloadFileRequest(
    $"{contactFile.FolderPath}/{contactFile.FileName}", contactFile.Storage)))
//... and save it to the "contact.vcf" file
using (var fileStream = File.Create("path/to/contact.vcf"))
{
    contactFileStream.CopyTo(fileStream);
}

// Also, you can get VCard object properties’ list using Contact API
var contactProperties = await emailApi.GetContactPropertiesAsync(new GetContactPropertiesRequest(
    "vcard", contactFile.FileName, contactFile.FolderPath, contactFile.Storage));
//All VCard’s properties are available as a list. Complex properties are represented as hierarchical structures.
//Let's print all primitive properties’ values:
var primitiveProperties = contactProperties.InternalProperties
    .Where(property => property is PrimitiveObject)
    .Select(property => property as PrimitiveObject)
    .ToList();
foreach(var primitiveProperty in primitiveProperties)
{
    System.Console.WriteLine($"Property name: {primitiveProperty.Name}, value: {primitiveProperty.Value}");
}
```

If image is not located on storage yet, it can be converted to Base64 and parsed using [AiBcrParse](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/docs/EmailApi.md#aibcrparse)/[AiBcrParseAsync](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/docs/EmailApi.md#aibcrparseasync) methods:
```csharp
//Read image from file and convert it to Base64 string
var bytes = File.ReadAllBytes("some/business/card/image/file/on/disk");
var base64Image = Convert.ToBase64String(bytes);
var result = await emailApi.AiBcrParseAsync(new AiBcrParseRequest(new AiBcrBase64Rq(null,
    new List<AiBcrBase64Image> {new AiBcrBase64Image(true, base64Image)})));
//Result contains all recognized VCard objects (only the one in our case)
var contactProperties = result.Value.First();

//VCard object is available as a list of properties, without any external calls:
var primitiveProperties = contactProperties.InternalProperties
    .Where(property => property is PrimitiveObject)
    .Select(property => property as PrimitiveObject)
    .ToList();
foreach(var primitiveProperty in primitiveProperties)
{
    System.Console.WriteLine($"Property name: {primitiveProperty.Name}, value: {primitiveProperty.Value}");
}
```