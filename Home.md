# Base64.sol

A Solidity library for encoding and decoding Base64 strings, implementing RFC 4648 standard. This library provides efficient Base64 encoding and decoding operations using memory-safe assembly.

## Structs
No structs defined in this library.

## Events
No events defined in this library.

## Functions

### encode
```solidity
function encode(bytes memory data, bool fileSafe, bool noPadding) internal pure returns (string memory result)
```

Encodes `data` using the base64 encoding described in RFC 4648.
See: https://datatracker.ietf.org/doc/html/rfc4648

**Parameters:**
- `data`: The bytes data to be encoded
- `fileSafe`: When true, replaces '+' with '-' and '/' with '_' in the output
- `noPadding`: When true, strips away the padding characters ('=')

**Returns:**
- `result`: The base64 encoded string

### encode
```solidity
function encode(bytes memory data) internal pure returns (string memory result)
```

Encodes `data` using the base64 encoding described in RFC 4648.
This is a convenience function equivalent to `encode(data, false, false)`.

**Parameters:**
- `data`: The bytes data to be encoded

**Returns:**
- `result`: The base64 encoded string

### encode
```solidity
function encode(bytes memory data, bool fileSafe) internal pure returns (string memory result)
```

Encodes `data` using the base64 encoding described in RFC 4648.
This is a convenience function equivalent to `encode(data, fileSafe, false)`.

**Parameters:**
- `data`: The bytes data to be encoded
- `fileSafe`: When true, replaces '+' with '-' and '/' with '_' in the output

**Returns:**
- `result`: The base64 encoded string

### decode
```solidity
function decode(string memory data) internal pure returns (bytes memory result)
```

Decodes base64 encoded `data` back to bytes.

**Supported Standards:**
- RFC 4648 (both standard and file-safe mode)
- RFC 3501 (63: ',')

**Limitations:**
- Does not support line breaks

**Important Note:**
For performance reasons, this function will NOT revert on invalid `data` inputs.
Outputs for invalid inputs will simply be undefined behaviour.
It is the user's responsibility to ensure that the `data` is a valid base64 encoded string.

**Parameters:**
- `data`: The base64 encoded string to decode

**Returns:**
- `result`: The decoded bytes data