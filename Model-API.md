There are 2 ways to operate with Eml/VCard/iCalendar files available in Aspose.Email Cloud.
### Property sets
First is operating files as property sets. For example, to create iCalendar file using property set ([createCalendar](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#CreateCalendar)):

```typescript
var fileName = uuidv4() + '.ics';
startDate = (startDate == null) ? getDate(undefined, 1) : startDate;
var endDate = getDate(startDate, 1);
await api.createCalendar(new requests.CreateCalendarRequest(
    fileName,
    new models.HierarchicalObjectRequest(
        new models.HierarchicalObject(
            'CALENDAR',
            undefined, [
                new models.PrimitiveObject("LOCATION", undefined, "location"),
                new models.PrimitiveObject("STARTDATE", undefined, startDate.toUTCString()),
                new models.PrimitiveObject("ENDDATE", undefined, endDate.toUTCString()),
                new models.HierarchicalObject("ORGANIZER", undefined, [
                        new models.PrimitiveObject("ADDRESS", undefined, "organizer@aspose.com"),
                        new models.PrimitiveObject("DISPLAYNAME", undefined, "Organizer Name")
                    ]),
                new models.HierarchicalObject("ATTENDEES", undefined, [
                    new models.IndexedHierarchicalObject("ATTENDEE", undefined, 0, [
                        new models.PrimitiveObject("ADDRESS", undefined, "attendee@aspose.com"),
                        new models.PrimitiveObject("DISPLAYNAME", undefined, "Attendee Name")
                    ])
                ])]
        ),
        new models.StorageFolderLocation(storage, folder)
    )
));
```
### Model API
And second way is **Model API**, where files are represented using models.

#### Operate iCalendar using Model API
iCalendar Model API supports:
- Get iCalendar file from Storage as CalendarDto ([getCalendarModel](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#GetCalendarModel))
- Save CalendarDto to file on Storage ([saveCalendarModel](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#SaveCalendarModel))
- Get list of iCalendar files from Storage folder ([getCalendarModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#GetCalendarModelList))
- Get iCalendar file from Storage as AlternateView ([getCalendarModelAsAlternate](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#GetCalendarModelAsAlternate))
- Convert CalendarDto to AlternateView ([convertCalendarModelToAlternate](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#ConvertCalendarModelToAlternate))

See examples below:
First, we can create [**CalendarDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/CalendarDto.md) object:

```typescript
var calendar = new models.CalendarDto();
calendar.attendees = [
    new models.MailAddress('Attendee Name', 'attendee@aspose.com', 'Accepted')
];
calendar.description = 'Some description';
calendar.summary = 'Some summary';
calendar.organizer = new models.MailAddress('Organizer Name', 'organizer@aspose.com');
calendar.startDate = getDate(undefined, 1);
calendar.endDate = getDate(calendar.startDate, 1);
calendar.location = 'Some location';
```
This model could be saved as an .ics file:
```typescript
var folderLocation = new models.StorageFolderLocation(storage, folder);
var calendarFile = uuidv4() + '.ics';
await api.saveCalendarModel(
    new requests.SaveCalendarModelRequest(
        calendarFile,
        new models.StorageModelRqOfCalendarDto(
            calendar, folderLocation)));
```
Or converted to an [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/AlternateView.md):
```typescript
var alternate = await api.convertCalendarModelToAlternate(
    new requests.ConvertCalendarModelToAlternateRequest(
        new models.CalendarDtoAlternateRq(calendar, 'Create')));
```
This AlternateView can be added to [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailDto.md) object, which is also a part of Model API:
#### Operate Email using Model API
Email Model API supports:
- Get email document (EML/MHT/MSG/HTML) from storage as EmailDto ([getEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#GetEmailModel))
- Save EmailDto to file on storage, using one of supported formats ([saveEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#SaveEmailModel))
- Get list of email documents from Storage folder ([getEmailModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#GetEmailModelList))
- Send email using built-in client ([sendEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#SendEmailModel))
- Add an email to specified folder in email account ([appendEmailModelMessage](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#AppendEmailModelMessage))
- Fetch message from email account ([fetchEmailModel](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#FetchEmailModel))
- Get messages from email account folder ([listEmailModels](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#ListEmailModels))

Create [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailDto.md) object with [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/AlternateView.md) from previous example:
```typescript
var email = new models.EmailDto();
email.alternateViews = [alternate.body];
email.from = new models.MailAddress('From address', 'organizer@aspose.com');
email.to = [new models.MailAddress('To address', 'attendee@aspose.com')];
email.subject = 'Some subject';
email.body = 'Some body';
```
The email variable now represents an email message with iCalendar in it. This email can be saved to an .eml file:
```typescript
var emailFile = uuidv4() + '.eml';
await api.saveEmailModel(
    new requests.SaveEmailModelRequest(
        'Eml', emailFile, new models.StorageModelRqOfEmailDto(
            email, folderLocation)));
```
Also, the email can be sent to `attendee@aspose.com` using built-in email client:
```typescript
//First, if there is no email client account configuration on storage:
//Create an IMAP account
var imapFile = uuidv4() + '.account';
await api.saveMailAccount(
    new requests.SaveMailAccountRequest(
        new models.SaveEmailAccountRequest(
            'imap.aspose.com', 993, 'organizer@aspose.com', 'Auto', 'IMAP', 'IMAP Account',
            new models.StorageFileLocation(storage, folder, imapFile), 'OrganizerPassword')));
//Create a SMTP account
var smtpFile = uuidv4() + '.account';
await api.saveMailAccount(
    new requests.SaveMailAccountRequest(
        new models.SaveEmailAccountRequest(
            'smtp.aspose.com', 465, 'organizer@aspose.com', 'Auto', 'SMTP', 'SMTP Account',
            new models.StorageFileLocation(storage, folder, smtpFile), 'OrganizerPassword')));

//Then, send the email
await api.sendEmailModel(
    new requests.SendEmailModelRequest(
        new models.SendEmailModelRq(
            imapFile, smtpFile, folderLocation, email)));
```

#### Operate VCard using Model API
VCard Model API supports:
- Get VCard file from storage as [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/ContactDto.md) ([getContactModel](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#GetContactModel))
- Save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/ContactDto.md) to Storage ([saveContactModel](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#SaveContactModel))
- Get list of VCard files from Storage folder ([getContactModelList](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#GetContactModelList))
- Recognize VCard from image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/ContactDto.md) ([aiBcrParseModel](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#AiBcrParseModel))

Create [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/ContactDto.md):
```typescript
var contact = new models.ContactDto();
contact.gender = 'Male';
contact.surname = 'Thomas';
contact.givenName = 'Alex';
contact.emailAddresses = [new models.EmailAddress(
    new models.EnumWithCustomOfEmailAddressCategory('Work'),
    'Alex Thomas', true, undefined, 'alex.thomas@work.com')];
contact.phoneNumbers = [new models.PhoneNumber(
    new models.EnumWithCustomOfPhoneNumberCategory('Work'),
    '+49211424721', true)];
```
Here `EnumWithCustom` is an enumeration with the custom value support. It has 2 fields: `value` and `description`. `description` field is used only if `value` is `'Custom'`. For example, if you want to create a phone number with the category `'For friends'`:

```typescript
number.Category = new models.EnumWithCustomOfPhoneNumberCategory(
    'Custom', 'For friends');
```

To save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/ContactDto.md) to the storage:

```typescript
var contactFile = uuidv4() + '.vcf';
await api.saveContactModel(
    new requests.SaveContactModelRequest(
        'VCard', contactFile, new models.StorageModelRqOfContactDto(
            contact, new models.StorageFolderLocation(storage, folder))));
```

To parse an image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/ContactDto.md):
```typescript
var imageData = fs.readFileSync(imageFilePath).toString('base64');
var result = await api.aiBcrParseModel(new requests.AiBcrParseModelRequest(
    new models.AiBcrBase64Rq(
        undefined, [new models.AiBcrBase64Image(true, imageData)])));
var firstVCard = result.body.value[0];
console.log(firstVCard.displayName);
```