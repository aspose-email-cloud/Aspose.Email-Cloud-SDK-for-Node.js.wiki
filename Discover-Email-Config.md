This is an automated email configuration discovery API. It performs more than 5 different configuration discovery methods simultaneously to support maximum count of email providers.
There are 3 different discover methods:
### Discover without validation
The simplest way to discover email configuration is calling [discoverEmailConfig](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#discoveremailconfig) method:
```typescript
var configs = await api.discoverEmailConfig(
    new requests.DiscoverEmailConfigRequest(
        'example@gmail.com'));
```
This method performs email configuration discovery using all methods that do not require validation. All methods invoked in parallel and best result is returned to user.
`DiscoverEmailConfigRequest` contains one extra field - `fastProcessing`. This field determines that there is no need in best possible result. If `fastProcessing` is set to `true`, service will also run all discover methods in parallel and return first succesfull result without waiting for others:
```typescript
var configs = await api.discoverEmailConfig(
    new requests.DiscoverEmailConfigRequest(
        'example@gmail.com', true));
```
`discoverEmailConfig` returns list of `EmailAccountConfig` objects. Use reference documentation to see list of available configuration fields: [EmailAccountConfig reference](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailAccountConfig.md)
`ExtraInfo` field contains extra information like OWA or EWS urls, enable protocol instructions, etc.
For example, to print IMAP configuration for gmail to console:
```typescript
var imap = configs.body.value.filter(
    item => item.protocolType == 'IMAP')[0];
console.log(imap);
```
This code will print text like:
```
EmailAccountConfig {
  displayName: 'gmail.com',
  protocolType: 'IMAP',
  host: 'imap.gmail.com',
  port: 993,
  socketType: 'SSLAuto',
  authenticationTypes: [],
  extraInfo: [],
  isValidated: false
}
```

### Discover with validation
To discover email configuration with validation, use methods [discoverEmailConfigOauth](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#discoveremailconfigoauth) and [discoverEmailConfigPassword](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#discoveremailconfigpassword).
This methods use all algorithms from `discoverEmailConfig` and some extra. Also, discovered configuration will be validated, if it is possible. Service will try to connect to all discovered protocols using provided auth data.
#### Discover using password
To discover using password authentication [discoverEmailConfigPassword](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#discoveremailconfigpassword) method is used:
```typescript
var configs = await api.discoverEmailConfigPassword(
    new requests.DiscoverEmailConfigPasswordRequest(
        new models.DiscoverEmailConfigPassword(
            'example@gmail.com', true, undefined,
            'example.password')));
```
You can also provide `login`, if it is not same as `address`.
#### Discover using OAuth 2.0
To discover using OAuth 2.0 use [discoverEmailConfigOauth](https://github.com/aspose-email-cloud/aspose-email-cloud-node/blob/master/doc/EmailApi.md#discoveremailconfigoauth) method:
```typescript
var configs = await api.discoverEmailConfigOauth(
    new requests.DiscoverEmailConfigOauthRequest(
        new models.DiscoverEmailConfigOauth(
            'example@gmail.com', true, undefined,
            'client-id', 'client-secret', 'refresh-token')));
```
You can provide `login`, if it is not same as `address`. You can also provide `requestUrl` (an url to obtain access token). For some servers `requestUrl` is discovered automatically.