# Base64.sol

A Solidity library for Base64 encoding and decoding operations. This library provides efficient implementations using memory-safe assembly.

## Functions

### encode(data, fileSafe, noPadding)
```solidity
function encode(bytes memory data, bool fileSafe, bool noPadding) internal pure returns (string memory result)
```
Encodes `data` using the base64 encoding described in RFC 4648.
See: https://datatracker.ietf.org/doc/html/rfc4648

**Parameters:**
- `data`: The bytes data to be encoded
- `fileSafe`: When true, replaces '+' with '-' and '/' with '_'
- `noPadding`: When true, strips away the padding

### encode(data)
```solidity
function encode(bytes memory data) internal pure returns (string memory result)
```
Encodes `data` using the base64 encoding described in RFC 4648.
Equivalent to `encode(data, false, false)`.

### encode(data, fileSafe)
```solidity
function encode(bytes memory data, bool fileSafe) internal pure returns (string memory result)
```
Encodes `data` using the base64 encoding described in RFC 4648.
Equivalent to `encode(data, fileSafe, false)`.

### decode(data)
```solidity
function decode(string memory data) internal pure returns (bytes memory result)
```
Decodes base64 encoded `data`.

**Supports:**
- RFC 4648 (both standard and file-safe mode)
- RFC 3501 (63: ',')

**Does not support:**
- Line breaks

**Note:** For performance reasons, this function will NOT revert on invalid `data` inputs.
Outputs for invalid inputs will simply be undefined behaviour.
It is the user's responsibility to ensure that the `data`
is a valid base64 encoded string.