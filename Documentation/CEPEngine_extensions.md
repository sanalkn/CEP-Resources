## CEPEngine Extensions API

Public APIs exposed via `CEPEngine_extensions.js` (bridge to native Chrome/CEF layer). Version differences noted per 4.x/5.x/6.x.

### Namespaces
- **cep.fs**: file system APIs
- **cep.process**: process management
- **cep.util**: utilities (open URL, credentials)
- **cep.encoding.convertion**: encoding helpers

### Error/consts
- `cep.fs.NO_ERROR, ERR_*`
- `cep.process.ERR_EXCEED_MAX_NUM_PROCESS`
- `cep.util.ERR_INVALID_URL, DEPRECATED_API`
- `cep.encoding.UTF8, Base64`

### cep.fs
- `showOpenDialog(allowMultipleSelection, chooseDirectory, title, initialPath, fileTypes) -> { data: string[], err }` (4.x+)
- `showOpenDialogEx(allowMultipleSelection, chooseDirectory, title, initialPath, fileTypes, friendlyFilePrefix, prompt) -> { data: string[], err }` (5.x+, enhanced in 6.x)
- `showSaveDialogEx(title, initialPath, fileTypes, defaultName, friendlyFilePrefix, prompt, nameFieldLabel) -> { data: string, err }` (5.x+)
- `readdir(path) -> { data: string[], err }`
- `makedir(path) -> { err }`
- `rename(oldPath, newPath) -> { err }`
- `stat(path) -> { data: { isFile(): boolean, isDirectory(): boolean, mtime }, err }`
- `readFile(path, encoding='UTF-8') -> { data: string, err }`
- `writeFile(path, data, encoding='UTF-8') -> { err }`
- `chmod(path, mode) -> { err }`
- `deleteFile(path) -> { err }`

### cep.process
- `createProcess(exePath, ...args) -> { data: pid, err }`
- `stdout(pid, callback) -> { err }`
- `stderr(pid, callback) -> { err }`
- `stdin(pid, data) -> { err }`
- `getWorkingDirectory(pid) -> { data: string, err }`
- `waitfor(pid) -> { err }`
- `onquit(pid, callback) -> { err }`
- `isRunning(pid) -> { data: boolean, err }`
- `terminate(pid) -> { err }`

### cep.util
- `openURLInDefaultBrowser(url) -> { err }` (http/https/file/mailto only)
- `registerExtensionUnloadCallback(callback) -> { err: DEPRECATED_API }` (5.x/6.x)
- `storeProxyCredentials(username, password) -> { err }` (6.x)

### cep.encoding.convertion
- `utf8_to_b64(str) -> string`
- `b64_to_utf8(base64str) -> string`
- `binary_to_b64(binary) -> string`
- `b64_to_binary(base64str) -> string`
- `ascii_to_b64(ascii) -> string`
- `b64_to_ascii(base64str) -> string`

### Examples
```javascript
// Open file picker for images
const result = cep.fs.showOpenDialogEx(
  true, false, 'Select Images', '', ['gif','jpg','png','svg'],
  'Images (*.gif;*.jpg;*.png;*.svg)', 'Open'
);
if (result.err === cep.fs.NO_ERROR) {
  console.log(result.data);
}

// Read/write a file
const txt = cep.fs.readFile('/tmp/file.txt').data;
cep.fs.writeFile('/tmp/out.txt', txt);

// Launch a process
const run = cep.process.createProcess('/usr/bin/env', 'node', '--version');
if (run.data > 0) {
  cep.process.stdout(run.data, function(outputChunk){
    console.log('STDOUT:', outputChunk);
  });
}

// Open URL
cep.util.openURLInDefaultBrowser('https://example.com');
```
