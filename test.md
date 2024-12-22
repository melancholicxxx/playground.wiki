# Base64

## Functions

### encode
```solidity
function encode(bytes memory data, bool fileSafe, bool noPadding) internal pure returns (string memory result)
```
- **Description**: Encodes `data` using the base64 encoding described in RFC 4648.
- **Parameters**:
  - `data`: The input data to be encoded.
  - `fileSafe`: A boolean indicating whether to replace '+' with '-' and '/' with '_'.
  - `noPadding`: A boolean indicating whether to strip away the padding.

### encode
```solidity
function encode(bytes memory data) internal pure returns (string memory result)
```
- **Description**: Encodes `data` using the base64 encoding described in RFC 4648.
- **Parameters**:
  - `data`: The input data to be encoded.
- **Equivalent to**: `encode(data, false, false)`.

### encode
```solidity
function encode(bytes memory data, bool fileSafe) internal pure returns (string memory result)
```
- **Description**: Encodes `data` using the base64 encoding described in RFC 4648.
- **Parameters**:
  - `data`: The input data to be encoded.
  - `fileSafe`: A boolean indicating whether to replace '+' with '-' and '/' with '_'.
- **Equivalent to**: `encode(data, fileSafe, false)`.

### decode
```solidity
function decode(string memory data) internal pure returns (bytes memory result)
```
- **Description**: Decodes base64 encoded `data`.
- **Supports**:
  - RFC 4648 (both standard and file-safe mode).
  - RFC 3501 (63: ',').
- **Does not support**: Line breaks.
- **Note**: This function will NOT revert on invalid `data` inputs. Outputs for invalid inputs will simply be undefined behaviour. It is the user's responsibility to ensure that the `data` is a valid base64 encoded string.