## AgoraLib API

Public API from `AgoraLib.js` (v6.0.0; introduced in v5.x). Depends on `Vulcan.js` and, for some APIs, `CSInterface.js`.

### Classes
- **AgoraLib**: main client
- **AgoraLibResponse**: `{ response: string, status: string, statusCode: string }`

### Status constants
See `AgoraLib.status`: `success`, `updateAvailable`, `entitlementAlreadyCreated`, `perpetualPurchase`, `trialPurchase`, `subscriptionPurchase`, `free`, and error statuses like `networkDisabledError`, `UserLoggedOutError`, `internalClientError`, etc.

### Methods
- **isEntitled(callback, ignoreACCC=false)**: Checks if current user is entitled to the active extension.
- **getPurchaseUrl(callback, straightToCheckout=false, ignoreACCC=false)**: Returns Adobe Add-ons purchase URL for the active extension.
- **createEntitlement(callback, ignoreACCC=false)**: Creates an entitlement for this extension; reads `CSXS/manifest.xml` to include `ExtensionBundleVersion`.

Notes:
- These methods send/receive `VulcanMessage`s on channels:
  - Request: `vulcan.SuiteMessage.cosy.exchangeplugin.ApiRequest`
  - Response: `vulcan.SuiteMessage.cosy.exchangeplugin.ApiResponse`
- Timeouts after 60s with `internalClientError`.

### Usage examples
```html
<script src="./Vulcan.js"></script>
<script src="./CSInterface.js"></script>
<script src="./AgoraLib.js"></script>
<script>
  const agora = new AgoraLib();
  agora.isEntitled(function(resp){
    console.log('Entitled?', resp.response, resp.status, resp.statusCode);
  });

  agora.getPurchaseUrl(function(resp){
    if (resp.statusCode === '0') {
      cep.util.openURLInDefaultBrowser(resp.response);
    }
  }, true);

  agora.createEntitlement(function(resp){
    console.log('Create entitlement:', resp.statusCode, resp.status);
  });
</script>
```
