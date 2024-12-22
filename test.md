```markdown
# Base64 Library Documentation

## Functions

### encode
```solidity
function encode(bytes memory data, bool fileSafe, bool noPadding) internal pure returns (string memory result)
```
description - Encodes `data` using the base64 encoding described in RFC 4648. The `fileSafe` parameter determines whether to replace '+' with '-' and '/' with '_'. The `noPadding` parameter indicates whether to strip away the padding.

### encode
```solidity
function encode(bytes memory data) internal pure returns (string memory result)
```
description - Encodes `data` using the base64 encoding described in RFC 4648. This function is equivalent to `encode(data, false, false)`.

### encode
```solidity
function encode(bytes memory data, bool fileSafe) internal pure returns (string memory result)
```
description - Encodes `data` using the base64 encoding described in RFC 4648. This function is equivalent to `encode(data, fileSafe, false)`.

### decode
```solidity
function decode(string memory data) internal pure returns (bytes memory result)
```
description - Decodes base64 encoded `data`. This function supports RFC 4648 (both standard and file-safe mode) and RFC 3501 (63: ','). It does not support line breaks. For performance reasons, this function will NOT revert on invalid `data` inputs. Outputs for invalid inputs will simply be undefined behaviour. It is the user's responsibility to ensure that the `data` is a valid base64 encoded string.
```