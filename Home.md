# Base64.sol

A library for encoding and decoding Base64 strings in Solidity, based on RFC 4648 standard.

## Structs
No structs defined in this contract.

## Events 
No events defined in this contract.

## Functions

### encode(bytes memory data, bool fileSafe, bool noPadding) → string memory result
Internal pure function that encodes bytes data into base64 string.

**Parameters:**
- `data` - The bytes data to encode
- `fileSafe` - If true, replaces '+' with '-' and '/' with '_' in the output
- `noPadding` - If true, removes the padding '=' characters from the output

**Returns:**
- `result` - The base64 encoded string

### encode(bytes memory data) → string memory result
Internal pure function that encodes bytes data into base64 string.
Equivalent to `encode(data, false, false)`.

**Parameters:**
- `data` - The bytes data to encode

**Returns:**
- `result` - The base64 encoded string

### encode(bytes memory data, bool fileSafe) → string memory result
Internal pure function that encodes bytes data into base64 string.
Equivalent to `encode(data, fileSafe, false)`.

**Parameters:**
- `data` - The bytes data to encode
- `fileSafe` - If true, replaces '+' with '-' and '/' with '_' in the output

**Returns:**
- `result` - The base64 encoded string

### decode(string memory data) → bytes memory result
Internal pure function that decodes a base64 encoded string back to bytes.

**Features:**
- Supports RFC 4648 (both standard and file-safe mode)
- Supports RFC 3501 (63: ',')
- Does not support line breaks

**Important Note:** For performance reasons, this function will NOT revert on invalid inputs. Outputs for invalid inputs will have undefined behavior. Users must ensure the input is a valid base64 encoded string.

**Parameters:**
- `data` - The base64 encoded string to decode

**Returns:**
- `result` - The decoded bytes 
