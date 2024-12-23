# LibClone

- Minimal proxy library.
- Minimal proxy:
  - Although the sw0nt pattern saves 5 gas over the ERC1167 pattern during runtime, it is not supported out-of-the-box on Etherscan. Hence, we choose to use the 0age pattern, which saves 4 gas over the ERC1167 pattern during runtime, and has the smallest bytecode.
  - Automatically verified on Etherscan.
- Minimal proxy (PUSH0 variant):
  - This is a new minimal proxy that uses the PUSH0 opcode introduced during Shanghai. It is optimized first for minimal runtime gas, then for minimal bytecode.
  - The PUSH0 clone functions are intentionally postfixed with a jarring "_PUSH0" as many EVM chains may not support the PUSH0 opcode in the early months after Shanghai. Please use with caution.
  - Automatically verified on Etherscan.
- Clones with immutable args (CWIA):
  - The implementation of CWIA here does NOT append the immutable args into the calldata passed into delegatecall. It is simply an ERC1167 minimal proxy with the immutable arguments appended to the back of the runtime bytecode.
  - Uses the identity precompile (0x4) to copy args during deployment.
- Minimal ERC1967 proxy:
  - A minimal ERC1967 proxy, intended to be upgraded with UUPS. This is NOT the same as ERC1967Factory's transparent proxy, which includes admin logic.
  - Automatically verified on Etherscan.
- Minimal ERC1967 proxy with immutable args:
  - Uses the identity precompile (0x4) to copy args during deployment.
  - Automatically verified on Etherscan.
- ERC1967I proxy:
  - An variant of the minimal ERC1967 proxy, with a special code path that activates if `calldatasize() == 1`. This code path skips the delegatecall and directly returns the `implementation` address. The returned implementation is guaranteed to be valid if the keccak256 of the proxy's code is equal to `ERC1967I_CODE_HASH`.
- ERC1967I proxy with immutable args:
  - An variant of the minimal ERC1967 proxy, with a special code path that activates if `calldatasize() == 1`. This code path skips the delegatecall and directly returns the
  - Uses the identity precompile (0x4) to copy args during deployment.
- Minimal ERC1967 beacon proxy:
  - A minimal beacon proxy, intended to be upgraded with an upgradable beacon.
  - Automatically verified on Etherscan.
- Minimal ERC1967 beacon proxy with immutable args:
  - Uses the identity precompile (0x4) to copy args during deployment.
  - Automatically verified on Etherscan.
- ERC1967I beacon proxy:
  - An variant of the minimal ERC1967 beacon proxy, with a special code path that activates if `calldatasize() == 1`. This code path skips the delegatecall and directly returns the `implementation` address. The returned implementation is guaranteed to be valid if the keccak256 of the proxy's code is equal to `ERC1967I_CODE_HASH`.
- ERC1967I proxy with immutable args:
  - An variant of the minimal ERC1967 beacon proxy, with a special code path that activates if `calldatasize() == 1`. This code path skips the delegatecall and directly returns the
  - Uses the identity precompile (0x4) to copy args during deployment.

## CONSTANTS

### CLONE_CODE_HASH
```solidity
bytes32 internal constant CLONE_CODE_HASH = 0x48db2cfdb2853fce0b464f1f93a1996469459df3ab6c812106074c4106a1eb1f;
```
The keccak256 of deployed code for the clone proxy, with the implementation set to `address(0)`.

### PUSH0_CLONE_CODE_HASH
```solidity
bytes32 internal constant PUSH0_CLONE_CODE_HASH = 0x67bc6bde1b84d66e267c718ba44cf3928a615d29885537955cb43d44b3e789dc;
```
The keccak256 of deployed code for the PUSH0 proxy, with the implementation set to `address(0)`.

### CWIA_CODE_HASH
```solidity
bytes32 internal constant CWIA_CODE_HASH = 0x3cf92464268225a4513da40a34d967354684c32cd0edd67b5f668dfe3550e940;
```
The keccak256 of deployed code for the ERC-1167 CWIA proxy, with the implementation set to `address(0)`.

### ERC1967_CODE_HASH
```solidity
bytes32 internal constant ERC1967_CODE_HASH = 0xaaa52c8cc8a0e3fd27ce756cc6b4e70c51423e9b597b11f32d3e49f8b1fc890d;
```
The keccak256 of the deployed code for the ERC1967 proxy.

### ERC1967I_CODE_HASH
```solidity
bytes32 internal constant ERC1967I_CODE_HASH = 0xce700223c0d4cea4583409accfc45adac4a093b3519998a9cbbe1504dadba6f7;
```
The keccak256 of the deployed code for the ERC1967I proxy.

### ERC1967_BEACON_PROXY_CODE_HASH
```solidity
bytes32 internal constant ERC1967_BEACON_PROXY_CODE_HASH = 0x14044459af17bc4f0f5aa2f658cb692add77d1302c29fe2aebab005eea9d1162;
```
The keccak256 of the deployed code for the ERC1967 beacon proxy.

### ERC1967I_BEACON_PROXY_CODE_HASH
```solidity
bytes32 internal constant ERC1967I_BEACON_PROXY_CODE_HASH = 0xf8c46d2793d5aa984eb827aeaba4b63aedcab80119212fce827309788735519a;
```
The keccak256 of the deployed code for the ERC1967I beacon proxy.

## CUSTOM ERRORS

### DeploymentFailed
```solidity
error DeploymentFailed();
```
Unable to deploy the clone.

### SaltDoesNotStartWith
```solidity
error SaltDoesNotStartWith();
```
The salt must start with either the zero address or `by`.

### ETHTransferFailed
```solidity
error ETHTransferFailed();
```
The ETH transfer has failed.

## MINIMAL PROXY OPERATIONS

These functions provide operations for deploying minimal proxy contracts using the specified implementation address.

### deployERC1967(address implementation)
```solidity
function deployERC1967(address implementation) internal returns (address instance)
```
Deploys a minimal ERC1967 proxy with `implementation`.

### clone(address implementation)
```solidity
function clone(address implementation) internal returns (address instance)
```
Deploys a clone of `implementation`.

### clone(uint256 value, address implementation)
```solidity
function clone(uint256 value, address implementation) internal returns (address instance)
```
Deploys a clone of `implementation`. Deposits `value` ETH during deployment.

### cloneDeterministic(address implementation, bytes32 salt)
```solidity
function cloneDeterministic(address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic clone of `implementation` with `salt`.

### cloneDeterministic(uint256 value, address implementation, bytes32 salt)
```solidity
function cloneDeterministic(uint256 value, address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic clone of `implementation` with `salt`. Deposits `value` ETH during deployment.

### initCode(address implementation)
```solidity
function initCode(address implementation) internal pure returns (bytes memory c)
```
Returns the initialization code of the clone of `implementation`.

### initCodeHash(address implementation)
```solidity
function initCodeHash(address implementation) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the clone of `implementation`.

### predictDeterministicAddress(address implementation, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddress(address implementation, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the clone of `implementation`, with `salt` by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

## MINIMAL PROXY OPERATIONS (PUSH0 VARIANT)

These functions offer operations for deploying minimal proxy contracts utilizing the PUSH0 opcode introduced in the Shanghai update.

### clone_PUSH0(address implementation)
```solidity
function clone_PUSH0(address implementation) internal returns (address instance)
```
Deploys a PUSH0 clone of `implementation`.

### clone_PUSH0(uint256 value, address implementation)
```solidity
function clone_PUSH0(uint256 value, address implementation) internal returns (address instance)
```
Deploys a PUSH0 clone of `implementation`. Deposits `value` ETH during deployment.

### cloneDeterministic_PUSH0(address implementation, bytes32 salt)
```solidity
function cloneDeterministic_PUSH0(address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic PUSH0 clone of `implementation` with `salt`.

### cloneDeterministic_PUSH0(uint256 value, address implementation, bytes32 salt)
```solidity
function cloneDeterministic_PUSH0(uint256 value, address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic PUSH0 clone of `implementation` with `salt`. Deposits `value` ETH during deployment.

### initCode_PUSH0(address implementation)
```solidity
function initCode_PUSH0(address implementation) internal pure returns (bytes memory c)
```
Returns the initialization code of the PUSH0 clone of `implementation`.

### initCodeHash_PUSH0(address implementation)
```solidity
function initCodeHash_PUSH0(address implementation) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the PUSH0 clone of `implementation`.

### predictDeterministicAddress_PUSH0(address implementation, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddress_PUSH0(address implementation, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the PUSH0 clone of `implementation`, with `salt` by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

## CLONES WITH IMMUTABLE ARGS OPERATIONS

These operations facilitate the deployment of clone contracts containing immutable arguments.

### clone(address implementation, bytes memory args)
```solidity
function clone(address implementation, bytes memory args) internal returns (address instance)
```
Deploys a clone of `implementation` with immutable arguments encoded in `args`.

### clone(uint256 value, address implementation, bytes memory args)
```solidity
function clone(uint256 value, address implementation, bytes memory args) internal returns (address instance)
```
Deploys a clone of `implementation` with immutable arguments encoded in `args`. Deposits `value` ETH during deployment.

### cloneDeterministic(address implementation, bytes memory args, bytes32 salt)
```solidity
function cloneDeterministic(address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic clone of `implementation` with immutable arguments encoded in `args` and `salt`.

### cloneDeterministic(uint256 value, address implementation, bytes memory args, bytes32 salt)
```solidity
function cloneDeterministic(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic clone of `implementation` with immutable arguments encoded in `args` and `salt`. Deposits `value` ETH during deployment.

### createDeterministicClone(address implementation, bytes memory args, bytes32 salt)
```solidity
function createDeterministicClone(address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Deploys a deterministic clone of `implementation` with immutable arguments encoded in `args` and `salt`. This method does not revert if the clone has already been deployed.

### createDeterministicClone(uint256 value, address implementation, bytes memory args, bytes32 salt)
```solidity
function createDeterministicClone(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Deploys a deterministic clone of `implementation` with immutable arguments encoded in `args` and `salt`. Deposits `value` ETH during deployment. This method does not revert if the clone has already been deployed.

### initCode(address implementation, bytes memory args)
```solidity
function initCode(address implementation, bytes memory args) internal pure returns (bytes memory c)
```
Returns the initialization code hash of the clone of `implementation` using immutable arguments encoded in `args`.

### initCodeHash(address implementation, bytes memory args)
```solidity
function initCodeHash(address implementation, bytes memory args) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the clone of `implementation` using immutable arguments encoded in `args`.

### predictDeterministicAddress(address implementation, bytes memory data, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddress(address implementation, bytes memory data, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the clone of `implementation` using immutable arguments encoded in `args`, with `salt`, by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

### argsOnClone(address instance)
```solidity
function argsOnClone(address instance) internal view returns (bytes memory args)
```
Equivalent to `argsOnClone(instance, 0, 2 ** 256 - 1)`.

### argsOnClone(address instance, uint256 start)
```solidity
function argsOnClone(address instance, uint256 start) internal view returns (bytes memory args)
```
Equivalent to `argsOnClone(instance, start, 2 ** 256 - 1)`.

### argsOnClone(address instance, uint256 start, uint256 end)
```solidity
function argsOnClone(address instance, uint256 start, uint256 end) internal view returns (bytes memory args)
```
Returns a slice of the immutable arguments on `instance` from `start` to `end`. `start` and `end` will be clamped to the range `[0, args.length]`. The `instance` MUST be deployed via the clone with immutable args functions. Otherwise, the behavior is undefined. Out-of-gas reverts if `instance` does not have any code.

## MINIMAL ERC1967 PROXY OPERATIONS

Utilize these functions to deploy minimal ERC1967 proxies intended for UUPS upgrades. Notably, these operations exclude admin logic.

### deployERC1967(uint256 value, address implementation)
```solidity
function deployERC1967(uint256 value, address implementation) internal returns (address instance)
```
Deploys a minimal ERC1967 proxy with `implementation`. Deposits `value` ETH during deployment.

### deployDeterministicERC1967(address implementation, bytes32 salt)
```solidity
function deployDeterministicERC1967(address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 proxy with `implementation` and `salt`.

### deployDeterministicERC1967(uint256 value, address implementation, bytes32 salt)
```solidity
function deployDeterministicERC1967(uint256 value, address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 proxy with `implementation` and `salt`. Deposits `value` ETH during deployment.

### createDeterministicERC1967(address implementation, bytes32 salt)
```solidity
function createDeterministicERC1967(address implementation, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 proxy with `implementation` and `salt`. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### createDeterministicERC1967(uint256 value, address implementation, bytes32 salt)
```solidity
function createDeterministicERC1967(uint256 value, address implementation, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 proxy with `implementation` and `salt`. Deposits `value` ETH during deployment. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### initCodeERC1967(address implementation)
```solidity
function initCodeERC1967(address implementation) internal pure returns (bytes memory c)
```
Returns the initialization code of the minimal ERC1967 proxy of `implementation`.

### initCodeHashERC1967(address implementation)
```solidity
function initCodeHashERC1967(address implementation) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the minimal ERC1967 proxy of `implementation`.

### predictDeterministicAddressERC1967(address implementation, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddressERC1967(address implementation, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967 proxy of `implementation`, with `salt` by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

## MINIMAL ERC1967 PROXY WITH IMMUTABLE ARGS OPERATIONS

Deploy minimal ERC1967 proxies with immutable arguments, intended for UUPS upgrades, and excluding admin logic.

### deployERC1967(address implementation, bytes memory args)
```solidity
function deployERC1967(address implementation, bytes memory args) internal returns (address instance)
```
Deploys a minimal ERC1967 proxy with `implementation` and `args`.

### deployERC1967(uint256 value, address implementation, bytes memory args)
```solidity
function deployERC1967(uint256 value, address implementation, bytes memory args) internal returns (address instance)
```
Deploys a minimal ERC1967 proxy with `implementation` and `args`. Deposits `value` ETH during deployment.

### deployDeterministicERC1967(address implementation, bytes memory args, bytes32 salt)
```solidity
function deployDeterministicERC1967(address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 proxy with `implementation`, `args` and `salt`.

### deployDeterministicERC1967(uint256 value, address implementation, bytes memory args, bytes32 salt)
```solidity
function deployDeterministicERC1967(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 proxy with `implementation`, `args` and `salt`. Deposits `value` ETH during deployment.

### createDeterministicERC1967(address implementation, bytes memory args, bytes32 salt)
```solidity
function createDeterministicERC1967(address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 proxy with `implementation`, `args` and `salt`. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### createDeterministicERC1967(uint256 value, address implementation, bytes memory args, bytes32 salt)
```solidity
function createDeterministicERC1967(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 proxy with `implementation`, `args` and `salt`. Deposits `value` ETH during deployment. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### initCodeERC1967(address implementation, bytes memory args)
```solidity
function initCodeERC1967(address implementation, bytes memory args) internal pure returns (bytes memory c)
```
Returns the initialization code of the minimal ERC1967 proxy of `implementation` and `args`.

### initCodeHashERC1967(address implementation, bytes memory args)
```solidity
function initCodeHashERC1967(address implementation, bytes memory args) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the minimal ERC1967 proxy of `implementation` and `args`.

### predictDeterministicAddressERC1967(address implementation, bytes memory args, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddressERC1967(address implementation, bytes memory args, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967 proxy of `implementation`, `args`, with `salt` by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

### argsOnERC1967(address instance)
```solidity
function argsOnERC1967(address instance) internal view returns (bytes memory args)
```
Equivalent to `argsOnERC1967(instance, start, 2 ** 256 - 1)`.

### argsOnERC1967(address instance, uint256 start)
```solidity
function argsOnERC1967(address instance, uint256 start) internal view returns (bytes memory args)
```
Equivalent to `argsOnERC1967(instance, start, 2 ** 256 - 1)`.

### argsOnERC1967(address instance, uint256 start, uint256 end)
```solidity
function argsOnERC1967(address instance, uint256 start, uint256 end) internal view returns (bytes memory args)
```
Returns a slice of the immutable arguments on `instance` from `start` to `end`. `start` and `end` will be clamped to the range `[0, args.length]`. The `instance` MUST be deployed via the ERC1967 with immutable args functions. Otherwise, the behavior is undefined. Out-of-gas reverts if `instance` does not have any code.

## ERC1967I PROXY OPERATIONS

This proxy involves a special code path activated when `calldatasize() == 1`, bypassing the delegatecall and directly returning the `implementation` address. The returned implementation is valid if the keccak256 of the proxy's code matches `ERC1967I_CODE_HASH`.

### deployERC1967I(address implementation)
```solidity
function deployERC1967I(address implementation) internal returns (address instance)
```
Deploys a ERC1967I proxy with `implementation`.

### deployERC1967I(uint256 value, address implementation)
```solidity
function deployERC1967I(uint256 value, address implementation) internal returns (address instance)
```
Deploys a ERC1967I proxy with `implementation`. Deposits `value` ETH during deployment.

### deployDeterministicERC1967I(address implementation, bytes32 salt)
```solidity
function deployDeterministicERC1967I(address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I proxy with `implementation` and `salt`.

### deployDeterministicERC1967I(uint256 value, address implementation, bytes32 salt)
```solidity
function deployDeterministicERC1967I(uint256 value, address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I proxy with `implementation` and `salt`. Deposits `value` ETH during deployment.

### createDeterministicERC1967I(address implementation, bytes32 salt)
```solidity
function createDeterministicERC1967I(address implementation, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I proxy with `implementation` and `salt`. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### createDeterministicERC1967I(uint256 value, address implementation, bytes32 salt)
```solidity
function createDeterministicERC1967I(uint256 value, address implementation, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I proxy with `implementation` and `salt`. Deposits `value` ETH during deployment. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### initCodeERC1967I(address implementation)
```solidity
function initCodeERC1967I(address implementation) internal pure returns (bytes memory c)
```
Returns the initialization code of the ERC1967I proxy of `implementation`.

### initCodeHashERC1967I(address implementation)
```solidity
function initCodeHashERC1967I(address implementation) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the ERC1967I proxy of `implementation`.

### predictDeterministicAddressERC1967I(address implementation, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddressERC1967I(address implementation, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967I proxy of `implementation`, with `salt` by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

## ERC1967I PROXY WITH IMMUTABLE ARGS OPERATIONS

Deploy ERC1967I proxies with immutable arguments. Involves a special code path activated when `calldatasize() == 1`, bypassing the delegatecall and directly returning the `implementation` address.

### deployERC1967I(address implementation, bytes memory args)
```solidity
function deployERC1967I(address implementation, bytes memory args) internal returns (address)
```
Deploys a minimal ERC1967I proxy with `implementation` and `args`.

### deployERC1967I(uint256 value, address implementation, bytes memory args)
```solidity
function deployERC1967I(uint256 value, address implementation, bytes memory args) internal returns (address instance)
```
Deploys a minimal ERC1967I proxy with `implementation` and `args`. Deposits `value` ETH during deployment.

### deployDeterministicERC1967I(address implementation, bytes memory args, bytes32 salt)
```solidity
function deployDeterministicERC1967I(address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I proxy with `implementation`, `args`, and `salt`.

### deployDeterministicERC1967I(uint256 value, address implementation, bytes memory args, bytes32 salt)
```solidity
function deployDeterministicERC1967I(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I proxy with `implementation`,`args`, and `salt`. Deposits `value` ETH during deployment.

### createDeterministicERC1967I(address implementation, bytes memory args, bytes32 salt)
```solidity
function createDeterministicERC1967I(address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I proxy with `implementation`, `args` and `salt`. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### createDeterministicERC1967I(uint256 value, address implementation, bytes memory args, bytes32 salt)
```solidity
function createDeterministicERC1967I(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I proxy with `implementation`,`args` and `salt`. Deposits `value` ETH during deployment. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### initCodeERC1967I(address implementation, bytes memory args)
```solidity
function initCodeERC1967I(address implementation, bytes memory args) internal pure returns (bytes memory c)
```
Returns the initialization code of the ERC1967I proxy of `implementation`and `args`.

### initCodeHashERC1967I(address implementation, bytes memory args)
```solidity
function initCodeHashERC1967I(address implementation, bytes memory args) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the ERC1967I proxy of `implementation` and `args.

### predictDeterministicAddressERC1967I(address implementation, bytes memory args, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddressERC1967I(address implementation, bytes memory args, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967I proxy of `implementation`, 'args` with `salt` by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

### argsOnERC1967I(address instance)
```solidity
function argsOnERC1967I(address instance) internal view returns (bytes memory args)
```
Equivalent to `argsOnERC1967I(instance, start, 2 ** 256 - 1)`.

### argsOnERC1967I(address instance, uint256 start)
```solidity
function argsOnERC1967I(address instance, uint256 start) internal view returns (bytes memory args)
```
Equivalent to `argsOnERC1967I(instance, start, 2 ** 256 - 1)`.

### argsOnERC1967I(address instance, uint256 start, uint256 end)
```solidity
function argsOnERC1967I(address instance, uint256 start, uint256 end) internal view returns (bytes memory args)
```
Returns a slice of the immutable arguments on `instance` from `start` to `end`. `start` and `end` will be clamped to the range `[0, args.length]`. The `instance` MUST be deployed via the ERC1967 with immutable args functions. Otherwise, the behavior is undefined. Out-of-gas reverts if `instance` does not have any code.

## ERC1967 BOOTSTRAP OPERATIONS

A bootstrap is a minimal UUPS implementation that allows an ERC1967 proxy pointing to it to be upgraded. The ERC1967 proxy can then be deployed to a deterministic address independent of the implementation.

### erc1967Bootstrap()
```solidity
function erc1967Bootstrap() internal returns (address)
```
Deploys the ERC1967 bootstrap if it has not been deployed.

### erc1967Bootstrap(address authorizedUpgrader)
```solidity
function erc1967Bootstrap(address authorizedUpgrader) internal returns (address bootstrap)
```
Deploys the ERC1967 bootstrap if it has not been deployed.

### bootstrapERC1967(address instance, address implementation)
```solidity
function bootstrapERC1967(address instance, address implementation) internal
```
Replaces the implementation at `instance`.

### bootstrapERC1967AndCall(address instance, address implementation, bytes memory data)
```solidity
function bootstrapERC1967AndCall(address instance, address implementation, bytes memory data) internal
```
Replaces the implementation at `instance`, and then call it with `data`.

### predictDeterministicAddressERC1967Bootstrap()
```solidity
function predictDeterministicAddressERC1967Bootstrap() internal view returns (address)
```
Returns the implementation address of the ERC1967 bootstrap for this contract.

### predictDeterministicAddressERC1967Bootstrap(address authorizedUpgrader, address deployer)
```solidity
function predictDeterministicAddressERC1967Bootstrap(address authorizedUpgrader, address deployer) internal pure returns (address)
```
Returns the implementation address of the ERC1967 bootstrap for this contract.

### initCodeERC1967Bootstrap(address authorizedUpgrader)
```solidity
function initCodeERC1967Bootstrap(address authorizedUpgrader) internal pure returns (bytes memory c)
```
Returns the initialization code of the ERC1967 bootstrap.

### initCodeHashERC1967Bootstrap(address authorizedUpgrader)
```solidity
function initCodeHashERC1967Bootstrap(address authorizedUpgrader) internal pure returns (bytes32)
```
Returns the initialization code hash of the ERC1967 bootstrap.

## MINIMAL ERC1967 BEACON PROXY OPERATIONS

Deploy operations for minimal ERC1967 beacon proxies, ensuring the beacon is always valid and returns a valid address upon a static call to `implementation()`.

### deployERC1967BeaconProxy(address beacon)
```solidity
function deployERC1967BeaconProxy(address beacon) internal returns (address instance)
```
Deploys a minimal ERC1967 beacon proxy.

### deployERC1967BeaconProxy(uint256 value, address beacon)
```solidity
function deployERC1967BeaconProxy(uint256 value, address beacon) internal returns (address instance)
```
Deploys a minimal ERC1967 beacon proxy. Deposits `value` ETH during deployment.

### deployDeterministicERC1967BeaconProxy(address beacon, bytes32 salt)
```solidity
function deployDeterministicERC1967BeaconProxy(address beacon, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 beacon proxy with `salt`.

### deployDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes32 salt)
```solidity
function deployDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 beacon proxy with `salt`. Deposits `value` ETH during deployment.

### createDeterministicERC1967BeaconProxy(address beacon, bytes32 salt)
```solidity
function createDeterministicERC1967BeaconProxy(address beacon, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 beacon proxy with `salt`. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### createDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes32 salt)
```solidity
function createDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 beacon proxy with `salt`. Deposits `value` ETH during deployment. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### initCodeERC1967BeaconProxy(address beacon)
```solidity
function initCodeERC1967BeaconProxy(address beacon) internal pure returns (bytes memory c)
```
Returns the initialization code of the minimal ERC1967 beacon proxy.

### initCodeHashERC1967BeaconProxy(address beacon)
```solidity
function initCodeHashERC1967BeaconProxy(address beacon) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the minimal ERC1967 beacon proxy.

### predictDeterministicAddressERC1967BeaconProxy(address beacon, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddressERC1967BeaconProxy(address beacon, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967 beacon proxy, with `salt` by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

## ERC1967 BEACON PROXY WITH IMMUTABLE ARGS OPERATIONS

Deploy minimal ERC1967 beacon proxies with immutable arguments, ensuring beacon validity and consistent implementation addresses.

### deployERC1967BeaconProxy(address beacon, bytes memory args)
```solidity
function deployERC1967BeaconProxy(address beacon, bytes memory args) internal returns (address instance)
```
Deploys a minimal ERC1967 beacon proxy with `args`.

### deployERC1967BeaconProxy(uint256 value, address beacon, bytes memory args)
```solidity
function deployERC1967BeaconProxy(uint256 value, address beacon, bytes memory args) internal returns (address instance)
```
Deploys a minimal ERC1967 beacon proxy with `args`. Deposits `value` ETH during deployment.

### deployDeterministicERC1967BeaconProxy(address beacon, bytes memory args, bytes32 salt)
```solidity
function deployDeterministicERC1967BeaconProxy(address beacon, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 beacon proxy with `args` and `salt`.

### deployDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt)
```solidity
function deployDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 beacon proxy with `args` and `salt`. Deposits `value` ETH during deployment.

### createDeterministicERC1967BeaconProxy(address beacon, bytes memory args, bytes32 salt)
```solidity
function createDeterministicERC1967BeaconProxy(address beacon, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 beacon proxy with `args` and `salt`. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### createDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt)
```solidity
function createDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 beacon proxy with `args` and `salt`. Deposits `value` ETH during deployment. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### initCodeERC1967BeaconProxy(address beacon, bytes memory args)
```solidity
function initCodeERC1967BeaconProxy(address beacon, bytes memory args) internal pure returns (bytes memory c)
```
Returns the initialization code of the minimal ERC1967 beacon proxy.

### initCodeHashERC1967BeaconProxy(address beacon, bytes memory args)
```solidity
function initCodeHashERC1967BeaconProxy(address beacon, bytes memory args) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the minimal ERC1967 beacon proxy with `args`.

### predictDeterministicAddressERC1967BeaconProxy(address beacon, bytes memory args, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddressERC1967BeaconProxy(address beacon, bytes memory args, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967 beacon proxy with `args`, with `salt` by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

### argsOnERC1967BeaconProxy(address instance)
```solidity
function argsOnERC1967BeaconProxy(address instance) internal view returns (bytes memory args)
```
Equivalent to `argsOnERC1967BeaconProxy(instance, start, 2 ** 256 - 1)`.

### argsOnERC1967BeaconProxy(address instance, uint256 start)
```solidity
function argsOnERC1967BeaconProxy(address instance, uint256 start) internal view returns (bytes memory args)
```
Equivalent to `argsOnERC1967BeaconProxy(instance, start, 2 ** 256 - 1)`.

### argsOnERC1967BeaconProxy(address instance, uint256 start, uint256 end)
```solidity
function argsOnERC1967BeaconProxy(address instance, uint256 start, uint256 end) internal view returns (bytes memory args)
```
Returns a slice of the immutable arguments on `instance` from `start` to `end`. `start` and `end` will be clamped to the range `[0, args.length]`. The `instance` MUST be deployed via the ERC1967 beacon proxy with immutable args functions. Otherwise, the behavior is undefined. Out-of-gas reverts if `instance` does not have any code.

## ERC1967I BEACON PROXY OPERATIONS

This proxy uses a special code path if `calldatasize() == 1`, bypassing the delegatecall to return the `implementation` address, validated by matching `ERC1967_BEACON_PROXY_CODE_HASH`.

### deployERC1967IBeaconProxy(address beacon)
```solidity
function deployERC1967IBeaconProxy(address beacon) internal returns (address instance)
```
Deploys a ERC1967I beacon proxy.

### deployERC1967IBeaconProxy(uint256 value, address beacon)
```solidity
function deployERC1967IBeaconProxy(uint256 value, address beacon) internal returns (address instance)
```
Deploys a ERC1967I beacon proxy. Deposits `value` ETH during deployment.

### deployDeterministicERC1967IBeaconProxy(address beacon, bytes32 salt)
```solidity
function deployDeterministicERC1967IBeaconProxy(address beacon, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I beacon proxy with `salt`.

### deployDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes32 salt)
```solidity
function deployDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I beacon proxy with `salt`. Deposits `value` ETH during deployment.

### createDeterministicERC1967IBeaconProxy(address beacon, bytes32 salt)
```solidity
function createDeterministicERC1967IBeaconProxy(address beacon, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I beacon proxy with `salt`. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### createDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes32 salt)
```solidity
function createDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I beacon proxy with `salt`. Deposits `value` ETH during deployment. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### initCodeERC1967IBeaconProxy(address beacon)
```solidity
function initCodeERC1967IBeaconProxy(address beacon) internal pure returns (bytes memory c)
```
Returns the initialization code of the ERC1967I beacon proxy.

### initCodeHashERC1967IBeaconProxy(address beacon)
```solidity
function initCodeHashERC1967IBeaconProxy(address beacon) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the ERC1967I beacon proxy.

### predictDeterministicAddressERC1967IBeaconProxy(address beacon, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddressERC1967IBeaconProxy(address beacon, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967I beacon proxy, with `salt` by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

## ERC1967I BEACON PROXY WITH IMMUTABLE ARGS OPERATIONS

Deploy ERC1967I beacon proxies with immutable arguments, ensuring valid implementation address returns through special code paths and code hash validation.

### deployERC1967IBeaconProxy(address beacon, bytes memory args)
```solidity
function deployERC1967IBeaconProxy(address beacon, bytes memory args) internal returns (address instance)
```
Deploys a ERC1967I beacon proxy with `args`.

### deployERC1967IBeaconProxy(uint256 value, address beacon, bytes memory args)
```solidity
function deployERC1967IBeaconProxy(uint256 value, address beacon, bytes memory args) internal returns (address instance)
```
Deploys a ERC1967I beacon proxy with `args`. Deposits `value` ETH during deployment.

### deployDeterministicERC1967IBeaconProxy(address beacon, bytes memory args, bytes32 salt)
```solidity
function deployDeterministicERC1967IBeaconProxy(address beacon, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I beacon proxy with `args` and `salt`.

### deployDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt)
```solidity
function deployDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I beacon proxy with `args` and `salt`. Deposits `value` ETH during deployment.

### createDeterministicERC1967IBeaconProxy(address beacon, bytes memory args, bytes32 salt)
```solidity
function createDeterministicERC1967IBeaconProxy(address beacon, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I beacon proxy with `args` and `salt`. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### createDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt)
```solidity
function createDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I beacon proxy with `args` and `salt`. Deposits `value` ETH during deployment. Note: This method is intended for use in ERC4337 factories, which are expected to NOT revert if the proxy is already deployed.

### initCodeERC1967IBeaconProxy(address beacon, bytes memory args)
```solidity
function initCodeERC1967IBeaconProxy(address beacon, bytes memory args) internal pure returns (bytes memory c)
```
Returns the initialization code of the ERC1967I beacon proxy with `args`.

### initCodeHashERC1967IBeaconProxy(address beacon, bytes memory args)
```solidity
function initCodeHashERC1967IBeaconProxy(address beacon, bytes memory args) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the ERC1967I beacon proxy with `args`.

### predictDeterministicAddressERC1967IBeaconProxy(address beacon, bytes memory args, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddressERC1967IBeaconProxy(address beacon, bytes memory args, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967I beacon proxy, with `args` and salt` by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

### argsOnERC1967IBeaconProxy(address instance)
```solidity
function argsOnERC1967IBeaconProxy(address instance) internal view returns (bytes memory args)
```
Equivalent to `argsOnERC1967IBeaconProxy(instance, start, 2 ** 256 - 1)`.

### argsOnERC1967IBeaconProxy(address instance, uint256 start)
```solidity
function argsOnERC1967IBeaconProxy(address instance, uint256 start) internal view returns (bytes memory args)
```
Equivalent to `argsOnERC1967IBeaconProxy(instance, start, 2 ** 256 - 1)`.

### argsOnERC1967IBeaconProxy(address instance, uint256 start, uint256 end)
```solidity
function argsOnERC1967IBeaconProxy(address instance, uint256 start, uint256 end) internal view returns (bytes memory args)
```
Returns a slice of the immutable arguments on `instance` from `start` to `end`. `start` and `end` will be clamped to the range `[0, args.length]`. The `instance` MUST be deployed via the ERC1967I beacon proxy with immutable args functions. Otherwise, the behavior is undefined. Out-of-gas reverts if `instance` does not have any code.

## OTHER OPERATIONS

Various utility operations related to proxy management and deterministic address prediction.

### implementationOf(address instance)
```solidity
function implementationOf(address instance) internal view returns (address result)
```
Returns `address(0)` if the implementation address cannot be determined.

### predictDeterministicAddress(bytes32 hash, bytes32 salt, address deployer)
```solidity
function predictDeterministicAddress(bytes32 hash, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address when a contract with initialization code hash, `hash`, is deployed with `salt`, by `deployer`. Note: The returned result has dirty upper 96 bits. Please clean if used in assembly.

### checkStartsWith(bytes32 salt, address by)
```solidity
function checkStartsWith(bytes32 salt, address by) internal pure
```
Requires that `salt` starts with either the zero address or `by`.

### argLoad(bytes memory args, uint256 offset)
```solidity
function argLoad(bytes memory args, uint256 offset) internal pure returns (bytes32 result)
```
Returns the `bytes32` at `offset` in `args`, without any bounds checks. To load an address, you can use `address(bytes20(argLoad(args, offset)))`.