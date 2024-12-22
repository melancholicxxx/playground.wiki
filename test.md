# EfficientHashLib

This library provides efficient implementations for performing keccak256 hashes using low-level assembly techniques. It supports hashing a variety of input types and structures, including individual values, arrays, and slices of bytes. This facilitates improved performance, especially when dealing with larger datasets, while avoiding the stack-too-deep error.

## hash(bytes32 v0)
```solidity
function hash(bytes32 v0) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0))`.

## hash(uint256 v0)
```solidity
function hash(uint256 v0) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0))`.

## hash(bytes32 v0, bytes32 v1)
```solidity
function hash(bytes32 v0, bytes32 v1) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1))`.

## hash(uint256 v0, uint256 v1)
```solidity
function hash(uint256 v0, uint256 v1) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2))`.

## hash(uint256 v0, uint256 v1, uint256 v2)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8, bytes32 v9)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8, bytes32 v9) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8, v9))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8, bytes32 v9, bytes32 v10)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8, bytes32 v9, bytes32 v10) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8, v9, v10))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8, uint256 v9)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8, uint256 v9) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8, v9))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8, bytes32 v9, bytes32 v10, bytes32 v11)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8, bytes32 v9, bytes32 v10, bytes32 v11) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8, v9, v10, v11))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8, uint256 v9, uint256 v10)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8, uint256 v9, uint256 v10) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8, v9, v10))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8, bytes32 v9, bytes32 v10, bytes32 v11, bytes32 v12)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8, bytes32 v9, bytes32 v10, bytes32 v11, bytes32 v12) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8, v9, v10, v11, v12))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8, uint256 v9, uint256 v10)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8, uint256 v9, uint256 v10) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8, v9, v10))`.

## hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8, bytes32 v9, bytes32 v10, bytes32 v11, bytes32 v12, bytes32 v13)
```solidity
function hash(bytes32 v0, bytes32 v1, bytes32 v2, bytes32 v3, bytes32 v4, bytes32 v5, bytes32 v6, bytes32 v7, bytes32 v8, bytes32 v9, bytes32 v10, bytes32 v11, bytes32 v12, bytes32 v13) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8, v9, v10, v11, v12, v13))`.

## hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8, uint256 v9, uint256 v10, uint256 v11, uint256 v12, uint256 v13)
```solidity
function hash(uint256 v0, uint256 v1, uint256 v2, uint256 v3, uint256 v4, uint256 v5, uint256 v6, uint256 v7, uint256 v8, uint256 v9, uint256 v10, uint256 v11, uint256 v12, uint256 v13) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(v0, v1, v2, v3, v4, v5, v6, v7, v8, v9, v10, v11, v12, v13))`.

## hash(bytes32[] memory buffer)
```solidity
function hash(bytes32[] memory buffer) internal pure returns (bytes32 result)
```
Returns `keccak256(abi.encode(buffer[0], .., buffer[buffer.length - 1]))`.

## set(bytes32[] memory buffer, uint256 i, bytes32 value)
```solidity
function set(bytes32[] memory buffer, uint256 i, bytes32 value) internal pure returns (bytes32[] memory)
```
Sets `buffer[i]` to `value`, without a bounds check. Returns the `buffer` for function chaining.

## set(bytes32[] memory buffer, uint256 i, uint256 value)
```solidity
function set(bytes32[] memory buffer, uint256 i, uint256 value) internal pure returns (bytes32[] memory)
```
Sets `buffer[i]` to `value`, without a bounds check. Returns the `buffer` for function chaining.

## malloc(uint256 n)
```solidity
function malloc(uint256 n) internal pure returns (bytes32[] memory buffer)
```
Returns `new bytes32[](n)`, without zeroing out the memory.

## free(bytes32[] memory buffer)
```solidity
function free(bytes32[] memory buffer) internal pure
```
Frees memory that has been allocated for `buffer`. No-op if `buffer.length` is zero, or if new memory has been allocated after `buffer`.

## eq(bytes32 a, bytes memory b)
```solidity
function eq(bytes32 a, bytes memory b) internal pure returns (bool result)
```
Returns `a == abi.decode(b, (bytes32))`.

## eq(bytes memory a, bytes32 b)
```solidity
function eq(bytes memory a, bytes32 b) internal pure returns (bool result)
```
Returns `abi.decode(a, (bytes32)) == a`.

## hash(bytes memory b, uint256 start, uint256 end)
```solidity
function hash(bytes memory b, uint256 start, uint256 end) internal pure returns (bytes32 result)
```
Returns the keccak256 of the slice from `start` to `end` (exclusive). `start` and `end` are byte offsets.

## hash(bytes memory b, uint256 start)
```solidity
function hash(bytes memory b, uint256 start) internal pure returns (bytes32 result)
```
Returns the keccak256 of the slice from `start` to the end of the bytes.

## hash(bytes memory b)
```solidity
function hash(bytes memory b) internal pure returns (bytes32 result)
```
Returns the keccak256 of the bytes.

## hashCalldata(bytes calldata b, uint256 start, uint256 end)
```solidity
function hashCalldata(bytes calldata b, uint256 start, uint256 end) internal pure returns (bytes32 result)
```
Returns the keccak256 of the slice from `start` to `end` (exclusive). `start` and `end` are byte offsets.

## hashCalldata(bytes calldata b, uint256 start)
```solidity
function hashCalldata(bytes calldata b, uint256 start) internal pure returns (bytes32 result)
```
Returns the keccak256 of the slice from `start` to the end of the bytes.

## hashCalldata(bytes calldata b)
```solidity
function hashCalldata(bytes calldata b) internal pure returns (bytes32 result)
```
Returns the keccak256 of the bytes.

## sha2(bytes32 b)
```solidity
function sha2(bytes32 b) internal view returns (bytes32 result)
```
Returns `sha256(abi.encode(b))`. Yes, it's more efficient.

## sha2(bytes memory b, uint256 start, uint256 end)
```solidity
function sha2(bytes memory b, uint256 start, uint256 end) internal view returns (bytes32 result)
```
Returns the sha256 of the slice from `start` to `end` (exclusive). `start` and `end` are byte offsets.

## sha2(bytes memory b, uint256 start)
```solidity
function sha2(bytes memory b, uint256 start) internal view returns (bytes32 result)
```
Returns the sha256 of the slice from `start` to the end of the bytes.

## sha2(bytes memory b)
```solidity
function sha2(bytes memory b) internal view returns (bytes32 result)
```
Returns the sha256 of the bytes.

## sha2Calldata(bytes calldata b, uint256 start, uint256 end)
```solidity
function sha2Calldata(bytes calldata b, uint256 start, uint256 end) internal view returns (bytes32 result)
```
Returns the sha256 of the slice from `start` to `end` (exclusive). `start` and `end` are byte offsets.

## sha2Calldata(bytes calldata b, uint256 start)
```solidity
function sha2Calldata(bytes calldata b, uint256 start) internal view returns (bytes32 result)
```
Returns the sha256 of the slice from `start` to the end of the bytes.

## sha2Calldata(bytes calldata b)
```solidity
function sha2Calldata(bytes calldata b) internal view returns (bytes32 result)
```
Returns the sha256 of the bytes.