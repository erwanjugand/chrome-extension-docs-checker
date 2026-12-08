> Documentation index: https://developer.chrome.com/docs/extensions/reference/api/llms.txt

<br />

<br />

## Description

The `browser.system.memory` API.

<br />

<br />

## Permissions

`system.memory`  

<br />

<br />

<br />

<br />

## Types

### MemoryInfo

#### Properties

- availableCapacity number

  The amount of available capacity, in bytes.
- capacity number

  The total amount of physical memory capacity, in bytes.

## Methods

### getInfo()

```typescript
browser.system.memory.getInfo(): Promise<MemoryInfo>
```

Get physical memory information.

#### Returns

- Promise\<[MemoryInfo](https://developer.chrome.com/docs/extensions/reference/api/system/memory.md.txt#type-MemoryInfo)\>
  Chrome 91+ browser.\* since Chrome 148

<br />