## Vulcan API

Public API from `Vulcan.js` (v6.0.0; similar in 5.x with naming differences for add/remove listener).

### Classes
- **Vulcan**: main interface (used via singleton `VulcanInterface`).
- **VulcanMessage**: cross-application message with XML/b64 payload helpers.

### Singleton
- **VulcanInterface: Vulcan**

### Vulcan methods
- **getTargetSpecifiers() -> string[]**: Returns app specifiers found locally.
- **launchApp(targetSpecifier: string, focus: boolean, cmdLine?: string) -> boolean**
- **isAppRunning(targetSpecifier: string) -> boolean**
- **isAppInstalled(targetSpecifier: string) -> boolean**
- **getAppPath(targetSpecifier: string) -> string**
- **addMessageListener(type: string, callback: (msg) => void, obj?: any)**
- **removeMessageListener(type: string, callback: (msg) => void, obj?: any)**
- **dispatchMessage(message: VulcanMessage)**
- **getPayload(message: VulcanMessage) -> string | null**

### VulcanMessage
- Static constants: `TYPE_PREFIX`, `SCOPE_SUITE`, `DEFAULT_APP_ID`, `DEFAULT_APP_VERSION`, `DEFAULT_DATA`.
- Methods:
  - `initialize(message)`
  - `xmlData() -> string`
  - `setPayload(payload: string)` (UTF-8 to base64, wraps with XML)
  - `getPayload() -> string | null` (extracts and decodes payload)
  - `toString() -> string`

### Usage example
```html
<script src="./Vulcan.js"></script>
<script>
  // Send a suite message
  const msg = new VulcanMessage('vulcan.SuiteMessage.myapp.Custom');
  msg.setPayload('<payload>hello</payload>');
  VulcanInterface.dispatchMessage(msg);

  // Listen
  VulcanInterface.addMessageListener('vulcan.SuiteMessage.myapp.Custom', function(message){
    const payload = VulcanInterface.getPayload(message);
    console.log('Received:', payload);
  });
</script>
```
