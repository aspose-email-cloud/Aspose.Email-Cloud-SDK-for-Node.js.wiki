Aspose.Email Cloud supports different Email message file formats:
- EML
- MSG
- MHTML
- HTML

Email message file can be downloaded from the Storage in any of these formats (use [getEmailAsFile](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#GetEmailAsFile)):
```typescript
var file = await api.getEmailAsFile(
    new requests.GetEmailAsFileRequest(
        'file.eml', //File name on the Storage
        'Msg',  //desired format
        'First Storage',    //The Storage name
        'folder/on/storage' //File location on the Storage
    ));
```

To convert an email message file from disk to desired format, use [convertEmail](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#ConvertEmail):
```typescript
var convertedFile = await api.convertEmail(
    new requests.ConvertEmailRequest(
        'Msg', fs.readFileSync('file/on/disk')));
```