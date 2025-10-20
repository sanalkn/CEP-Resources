## CSInterface API

Public classes and functions provided by `CSInterface.js` (v6.0.0; similar for v4.x/v5.x with noted differences).

### Classes
- **Version**: `{ major, minor, micro, special }`
- **VersionBound**: `{ version: Version, inclusive: boolean }`
- **VersionRange**: `{ lowerBound: VersionBound, upperBound?: VersionBound }`
- **Runtime**: `{ name: string, versionRange: VersionRange }`
- **Extension**: CEP extension metadata
- **CSEvent**: `{ type, scope, appId, extensionId, data }`
- **SystemPath**: enum-like constants: `USER_DATA`, `COMMON_FILES`, `MY_DOCUMENTS`, `APPLICATION (deprecated)`, `EXTENSION`, `HOST_APPLICATION`
- **ColorType**: `RGB`, `GRADIENT`, `NONE`
- **RGBColor**, **Direction**, **GradientStop**, **GradientColor**, **UIColor**
- **AppSkinInfo**: skin and color properties
- **HostEnvironment**: app info and `AppSkinInfo`
- **HostCapabilities**: feature flags
- **ApiVersion**: `{ major, minor, micro }`
- **MenuItemStatus**, **ContextMenuItemStatus**
- **CSInterface**

### Static constants
- `CSInterface.THEME_COLOR_CHANGED_EVENT`

### CSInterface instance methods
- **getHostEnvironment() -> HostEnvironment**: Refreshes and returns host environment.
- **closeExtension()**: Closes the current extension.
- **getSystemPath(pathType: SystemPath) -> string**: Returns system path; file:// prefixes normalized per OS.
- **evalScript(script: string, callback?: (result: string) => void)**: Evaluates ExtendScript in host; callback receives result or `EvalScript_ErrMessage`.
- **getApplicationID() -> string**
- **getHostCapabilities() -> HostCapabilities**
- **dispatchEvent(event: CSEvent)**
- **addEventListener(type: string, listener: Function, obj?: any)**
- **removeEventListener(type: string, listener: Function, obj?: any)**
- **requestOpenExtension(extensionId: string, params: string)**
- **getExtensions(extensionIds?: string[]) -> Extension[]**
- **getNetworkPreferences() -> any**
- **initResourceBundle() -> any**: Initializes `data-locale` bindings in DOM and returns bundle.
- **dumpInstallationInfo() -> string**: Returns file path where install info is written.
- **getOSInformation() -> string**
- **openURLInDefaultBrowser(url: string) -> number**: Uses `cep.util.openURLInDefaultBrowser`; returns error code.
- **getExtensionID() -> string**
- **getScaleFactor() -> number**
- **setScaleFactorChangedHandler(handler: Function)**
- **getCurrentApiVersion() -> ApiVersion**
- **setPanelFlyoutMenu(menuXml: string)** (v5.2+)
- **updatePanelMenuItem(menuItemLabel: string, enabled: boolean, checked: boolean) -> boolean** (v5.2+; requires `HostCapabilities.EXTENDED_PANEL_MENU`)
- **setContextMenu(menuXml: string, callback: (menuItemId: string) => void)** (v5.2+)
- **setContextMenuByJSON(menuJson: string, callback: (menuItemId: string) => void)** (v6.0+)
- **updateContextMenuItem(menuItemID: string, enabled: boolean, checked: boolean)** (v5.2+)
- **isWindowVisible() -> boolean** (v6.0+)
- **resizeContent(width: number, height: number)** (v6.0+)

### Usage examples
```html
<script src="./CSInterface.js"></script>
<script>
  const cs = new CSInterface();
  const env = cs.getHostEnvironment();
  console.log(env.appName, env.appVersion);

  cs.evalScript('app.activeDocument.name', function(result) {
    if (result !== 'EvalScript error.') {
      console.log('Active doc:', result);
    }
  });

  const evt = new CSEvent('com.example.hello', 'APPLICATION', cs.getApplicationID(), cs.getExtensionID());
  evt.data = { message: 'Hello from CEP' };
  cs.dispatchEvent(evt);
</script>
```

```javascript
// Context menu JSON (v6.0+)
const menu = JSON.stringify({
  menu: [
    { id: 'refresh', label: 'Refresh', enabled: true },
    { label: '---' },
    { id: 'about', label: 'About', enabled: true }
  ]
});
cs.setContextMenuByJSON(menu, function(menuItemId){
  if (menuItemId === 'refresh') location.reload();
});
```

### Notes and version differences
- v4.x lacks panel/context menu APIs and HiDPI handlers.
- v5.x adds flyout/context menu XML APIs.
- v6.x adds JSON context menus, `isWindowVisible`, and `resizeContent`.
