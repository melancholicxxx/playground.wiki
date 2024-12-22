# Solidity Documentation

## Functions

### encode
```solidity
function encode(bytes memory data, bool fileSafe, bool noPadding) internal pure returns (string memory result)
```
Description - Encodes `data` using the base64 encoding described in RFC 4648. It has options to make the output file-safe (replacing '+' with '-' and '/' with '_') and to strip away padding.

### encode
```solidity
function encode(bytes memory data) internal pure returns (string memory result)
```
Description - Encodes `data` using the base64 encoding described in RFC 4648. This is equivalent to `encode(data, false, false)`.

### encode
```solidity
function encode(bytes memory data, bool fileSafe) internal pure returns (string memory result)
```
Description - Encodes `data` using the base64 encoding described in RFC 4648. This is equivalent to `encode(data, fileSafe, false)`.

### decode
```solidity
function decode(string memory data) internal pure returns (bytes memory result)
```
Description - Decodes base64 encoded `data`. It supports RFC 4648 (both standard and file-safe mode) and RFC 3501 (63: ','). This function does not support line breaks and will not revert on invalid `data` inputs, leading to undefined behavior. It is the user's responsibility to ensure that the `data` is a valid base64 encoded string.