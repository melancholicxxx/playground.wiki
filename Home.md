# LibClone

This Solidity file implements a minimal proxy library providing various functions for deploying and managing minimal proxy contracts, as well as extensions that handle immutable arguments and ERC1967-style proxy patterns. The library includes optimizations for deploying lightweight proxy bytecode and offers several variants to accommodate different deployment strategies and bytecode needs. It also incorporates error handling mechanisms and checks for deterministic address predictions based on salt values.

## clone(implementation)
```solidity
function clone(address implementation) internal returns (address instance)
```
Deploys a clone of the implementation.

## clone(value, implementation)
```solidity
function clone(uint256 value, address implementation) internal returns (address instance)
```
Deploys a clone of the implementation and deposits value ETH during deployment.

## cloneDeterministic(implementation, salt)
```solidity
function cloneDeterministic(address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic clone of the implementation with salt.

## cloneDeterministic(value, implementation, salt)
```solidity
function cloneDeterministic(uint256 value, address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic clone of the implementation with salt and deposits value ETH during deployment.

## initCode(implementation)
```solidity
function initCode(address implementation) internal pure returns (bytes memory c)
```
Returns the initialization code of the clone of the implementation.

## initCodeHash(implementation)
```solidity
function initCodeHash(address implementation) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the clone of the implementation.

## predictDeterministicAddress(implementation, salt, deployer)
```solidity
function predictDeterministicAddress(address implementation, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the clone of the implementation with salt by deployer.

## clone_PUSH0(implementation)
```solidity
function clone_PUSH0(address implementation) internal returns (address instance)
```
Deploys a PUSH0 clone of the implementation.

## clone_PUSH0(value, implementation)
```solidity
function clone_PUSH0(uint256 value, address implementation) internal returns (address instance)
```
Deploys a PUSH0 clone of the implementation and deposits value ETH during deployment.

## cloneDeterministic_PUSH0(implementation, salt)
```solidity
function cloneDeterministic_PUSH0(address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic PUSH0 clone of the implementation with salt.

## cloneDeterministic_PUSH0(value, implementation, salt)
```solidity
function cloneDeterministic_PUSH0(uint256 value, address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic PUSH0 clone of the implementation with salt and deposits value ETH during deployment.

## initCode_PUSH0(implementation)
```solidity
function initCode_PUSH0(address implementation) internal pure returns (bytes memory c)
```
Returns the initialization code of the PUSH0 clone of the implementation.

## initCodeHash_PUSH0(implementation)
```solidity
function initCodeHash_PUSH0(address implementation) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the PUSH0 clone of the implementation.

## predictDeterministicAddress_PUSH0(implementation, salt, deployer)
```solidity
function predictDeterministicAddress_PUSH0(address implementation, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the PUSH0 clone of the implementation with salt by deployer.

## clone(implementation, args)
```solidity
function clone(address implementation, bytes memory args) internal returns (address instance)
```
Deploys a clone of the implementation with immutable arguments encoded in args.

## clone(value, implementation, args)
```solidity
function clone(uint256 value, address implementation, bytes memory args) internal returns (address instance)
```
Deploys a clone of the implementation with immutable arguments encoded in args and deposits value ETH during deployment.

## cloneDeterministic(implementation, args, salt)
```solidity
function cloneDeterministic(address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic clone of the implementation with immutable arguments encoded in args and salt.

## cloneDeterministic(value, implementation, args, salt)
```solidity
function cloneDeterministic(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic clone of the implementation with immutable arguments encoded in args and salt, and deposits value ETH during deployment.

## createDeterministicClone(implementation, args, salt)
```solidity
function createDeterministicClone(address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic clone of the implementation with immutable arguments encoded in args and salt. Does not revert if the clone has already been deployed.

## createDeterministicClone(value, implementation, args, salt)
```solidity
function createDeterministicClone(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic clone of the implementation with immutable arguments encoded in args and salt. Deposits value ETH during deployment. Does not revert if the clone has already been deployed.

## initCode(implementation, args)
```solidity
function initCode(address implementation, bytes memory args) internal pure returns (bytes memory c)
```
Returns the initialization code of the clone of the implementation using immutable arguments encoded in args.

## initCodeHash(implementation, args)
```solidity
function initCodeHash(address implementation, bytes memory args) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the clone of the implementation using immutable arguments encoded in args.

## predictDeterministicAddress(implementation, data, salt, deployer)
```solidity
function predictDeterministicAddress(address implementation, bytes memory data, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the clone of the implementation using immutable arguments encoded in args, with salt by deployer.

## argsOnClone(instance)
```solidity
function argsOnClone(address instance) internal view returns (bytes memory args)
```
Equivalent to argsOnClone(instance, 0, 2 ** 256 - 1).

## argsOnClone(instance, start)
```solidity
function argsOnClone(address instance, uint256 start) internal view returns (bytes memory args)
```
Returns a sliced portion of immutable arguments on the clone starting from a specific index.

## argsOnClone(instance, start, end)
```solidity
function argsOnClone(address instance, uint256 start, uint256 end) internal view returns (bytes memory args)
```
Returns a slice of the immutable arguments on the instance from start to end.

## deployERC1967(implementation)
```solidity
function deployERC1967(address implementation) internal returns (address instance)
```
Deploys a minimal ERC1967 proxy with implementation.

## deployERC1967(value, implementation)
```solidity
function deployERC1967(uint256 value, address implementation) internal returns (address instance)
```
Deploys a minimal ERC1967 proxy with implementation and deposits value ETH during deployment.

## deployDeterministicERC1967(implementation, salt)
```solidity
function deployDeterministicERC1967(address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 proxy with implementation and salt.

## deployDeterministicERC1967(value, implementation, salt)
```solidity
function deployDeterministicERC1967(uint256 value, address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 proxy with implementation and salt. Deposits value ETH during deployment.

## createDeterministicERC1967(implementation, salt)
```solidity
function createDeterministicERC1967(address implementation, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 proxy with implementation and salt. Does not revert if the proxy is already deployed.

## createDeterministicERC1967(value, implementation, salt)
```solidity
function createDeterministicERC1967(uint256 value, address implementation, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 proxy with implementation and salt. Deposits value ETH during deployment. Does not revert if the proxy is already deployed.

## initCodeERC1967(implementation)
```solidity
function initCodeERC1967(address implementation) internal pure returns (bytes memory c)
```
Returns the initialization code of the minimal ERC1967 proxy of implementation.

## initCodeHashERC1967(implementation)
```solidity
function initCodeHashERC1967(address implementation) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the minimal ERC1967 proxy of implementation.

## predictDeterministicAddressERC1967(implementation, salt, deployer)
```solidity
function predictDeterministicAddressERC1967(address implementation, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967 proxy of implementation, with salt by deployer.

## deployERC1967(implementation, args)
```solidity
function deployERC1967(address implementation, bytes memory args) internal returns (address instance)
```
Deploys a minimal ERC1967 proxy with implementation and args.

## deployERC1967(value, implementation, args)
```solidity
function deployERC1967(uint256 value, address implementation, bytes memory args) internal returns (address instance)
```
Deploys a minimal ERC1967 proxy with implementation and args. Deposits value ETH during deployment.

## deployDeterministicERC1967(implementation, args, salt)
```solidity
function deployDeterministicERC1967(address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 proxy with implementation, args, and salt.

## deployDeterministicERC1967(value, implementation, args, salt)
```solidity
function deployDeterministicERC1967(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 proxy with implementation, args, and salt. Deposits value ETH during deployment.

## createDeterministicERC1967(implementation, args, salt)
```solidity
function createDeterministicERC1967(address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 proxy with implementation, args, and salt. Does not revert if the proxy is already deployed.

## createDeterministicERC1967(value, implementation, args, salt)
```solidity
function createDeterministicERC1967(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 proxy with implementation, args, and salt. Deposits value ETH during deployment. Does not revert if the proxy is already deployed.

## initCodeERC1967(implementation, args)
```solidity
function initCodeERC1967(address implementation, bytes memory args) internal pure returns (bytes memory c)
```
Returns the initialization code of the minimal ERC1967 proxy of implementation and args.

## initCodeHashERC1967(implementation, args)
```solidity
function initCodeHashERC1967(address implementation, bytes memory args) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the minimal ERC1967 proxy of implementation and args.

## predictDeterministicAddressERC1967(implementation, args, salt, deployer)
```solidity
function predictDeterministicAddressERC1967(address implementation, bytes memory args, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967 proxy of implementation, args, with salt by deployer.

## argsOnERC1967(instance)
```solidity
function argsOnERC1967(address instance) internal view returns (bytes memory args)
```
Equivalent to argsOnERC1967(instance, start, 2 ** 256 - 1).

## argsOnERC1967(instance, start)
```solidity
function argsOnERC1967(address instance, uint256 start) internal view returns (bytes memory args)
```
Returns a sliced portion of immutable arguments on the ERC1967 instance starting from a specific index.

## argsOnERC1967(instance, start, end)
```solidity
function argsOnERC1967(address instance, uint256 start, uint256 end) internal view returns (bytes memory args)
```
Returns a slice of the immutable arguments on the instance from start to end. The instance must be deployed via the ERC1967 with immutable args functions.

## deployERC1967I(implementation)
```solidity
function deployERC1967I(address implementation) internal returns (address instance)
```
Deploys an ERC1967I proxy with implementation.

## deployERC1967I(value, implementation)
```solidity
function deployERC1967I(uint256 value, address implementation) internal returns (address instance)
```
Deploys an ERC1967I proxy with implementation and deposits value ETH during deployment.

## deployDeterministicERC1967I(implementation, salt)
```solidity
function deployDeterministicERC1967I(address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I proxy with implementation and salt.

## deployDeterministicERC1967I(value, implementation, salt)
```solidity
function deployDeterministicERC1967I(uint256 value, address implementation, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I proxy with implementation and salt. Deposits value ETH during deployment.

## createDeterministicERC1967I(implementation, salt)
```solidity
function createDeterministicERC1967I(address implementation, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I proxy with implementation and salt. Does not revert if the proxy is already deployed.

## createDeterministicERC1967I(value, implementation, salt)
```solidity
function createDeterministicERC1967I(uint256 value, address implementation, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I proxy with implementation and salt. Deposits value ETH during deployment. Does not revert if the proxy is already deployed.

## initCodeERC1967I(implementation)
```solidity
function initCodeERC1967I(address implementation) internal pure returns (bytes memory c)
```
Returns the initialization code of the ERC1967I proxy of implementation.

## initCodeHashERC1967I(implementation)
```solidity
function initCodeHashERC1967I(address implementation) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the ERC1967I proxy of implementation.

## predictDeterministicAddressERC1967I(implementation, salt, deployer)
```solidity
function predictDeterministicAddressERC1967I(address implementation, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967I proxy of implementation, with salt by deployer.

## deployERC1967I(implementation, args)
```solidity
function deployERC1967I(address implementation, bytes memory args) internal returns (address)
```
Deploys an ERC1967I proxy with the implementation and args.

## deployERC1967I(value, implementation, args)
```solidity
function deployERC1967I(uint256 value, address implementation, bytes memory args) internal returns (address instance)
```
Deploys an ERC1967I proxy with implementation and args. Deposits value ETH during deployment.

## deployDeterministicERC1967I(implementation, args, salt)
```solidity
function deployDeterministicERC1967I(address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I proxy with implementation, args, and salt.

## deployDeterministicERC1967I(value, implementation, args, salt)
```solidity
function deployDeterministicERC1967I(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I proxy with implementation, args, and salt. Deposits value ETH during deployment.

## createDeterministicERC1967I(implementation, args, salt)
```solidity
function createDeterministicERC1967I(address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I proxy with implementation, args, and salt. Does not revert if the proxy is already deployed.

## createDeterministicERC1967I(value, implementation, args, salt)
```solidity
function createDeterministicERC1967I(uint256 value, address implementation, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I proxy with implementation, args, and salt. Deposits value ETH during deployment. Does not revert if the proxy is already deployed.

## initCodeERC1967I(implementation, args)
```solidity
function initCodeERC1967I(address implementation, bytes memory args) internal pure returns (bytes memory c)
```
Returns the initialization code of the ERC1967I proxy of implementation and args.

## initCodeHashERC1967I(implementation, args)
```solidity
function initCodeHashERC1967I(address implementation, bytes memory args) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the ERC1967I proxy of implementation and args.

## predictDeterministicAddressERC1967I(implementation, args, salt, deployer)
```solidity
function predictDeterministicAddressERC1967I(address implementation, bytes memory args, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967I proxy of implementation, args, with salt by deployer.

## argsOnERC1967I(instance)
```solidity
function argsOnERC1967I(address instance) internal view returns (bytes memory args)
```
Equivalent to argsOnERC1967I(instance, start, 2 ** 256 - 1).

## argsOnERC1967I(instance, start)
```solidity
function argsOnERC1967I(address instance, uint256 start) internal view returns (bytes memory args)
```
Returns a sliced portion of immutable arguments on the ERC1967I instance starting from a specific index.

## argsOnERC1967I(instance, start, end)
```solidity
function argsOnERC1967I(address instance, uint256 start, uint256 end) internal view returns (bytes memory args)
```
Returns a slice of the immutable arguments on the instance from start to end. The instance must be deployed via the ERC1967 with immutable args functions.

## erc1967Bootstrap()
```solidity
function erc1967Bootstrap() internal returns (address)
```
Deploys the ERC1967 bootstrap if it has not been deployed.

## erc1967Bootstrap(authorizedUpgrader)
```solidity
function erc1967Bootstrap(address authorizedUpgrader) internal returns (address bootstrap)
```
Deploys the ERC1967 bootstrap if it has not been deployed.

## bootstrapERC1967(instance, implementation)
```solidity
function bootstrapERC1967(address instance, address implementation) internal
```
Replaces the implementation at instance.

## bootstrapERC1967AndCall(instance, implementation, data)
```solidity
function bootstrapERC1967AndCall(address instance, address implementation, bytes memory data) internal
```
Replaces the implementation at instance and then calls it with data.

## predictDeterministicAddressERC1967Bootstrap()
```solidity
function predictDeterministicAddressERC1967Bootstrap() internal view returns (address)
```
Returns the implementation address of the ERC1967 bootstrap for this contract.

## predictDeterministicAddressERC1967Bootstrap(authorizedUpgrader, deployer)
```solidity
function predictDeterministicAddressERC1967Bootstrap(address authorizedUpgrader, address deployer) internal pure returns (address)
```
Returns the implementation address of the ERC1967 bootstrap for this contract.

## initCodeERC1967Bootstrap(authorizedUpgrader)
```solidity
function initCodeERC1967Bootstrap(address authorizedUpgrader) internal pure returns (bytes memory c)
```
Returns the initialization code of the ERC1967 bootstrap.

## initCodeHashERC1967Bootstrap(authorizedUpgrader)
```solidity
function initCodeHashERC1967Bootstrap(address authorizedUpgrader) internal pure returns (bytes32)
```
Returns the initialization code hash of the ERC1967 bootstrap.

## deployERC1967BeaconProxy(beacon)
```solidity
function deployERC1967BeaconProxy(address beacon) internal returns (address instance)
```
Deploys a minimal ERC1967 beacon proxy.

## deployERC1967BeaconProxy(value, beacon)
```solidity
function deployERC1967BeaconProxy(uint256 value, address beacon) internal returns (address instance)
```
Deploys a minimal ERC1967 beacon proxy and deposits value ETH during deployment.

## deployDeterministicERC1967BeaconProxy(beacon, salt)
```solidity
function deployDeterministicERC1967BeaconProxy(address beacon, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 beacon proxy with salt.

## deployDeterministicERC1967BeaconProxy(value, beacon, salt)
```solidity
function deployDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 beacon proxy with salt. Deposits value ETH during deployment.

## createDeterministicERC1967BeaconProxy(beacon, salt)
```solidity
function createDeterministicERC1967BeaconProxy(address beacon, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 beacon proxy with salt. Does not revert if the proxy is already deployed.

## createDeterministicERC1967BeaconProxy(value, beacon, salt)
```solidity
function createDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 beacon proxy with salt. Deposits value ETH during deployment. Does not revert if the proxy is already deployed.

## initCodeERC1967BeaconProxy(beacon)
```solidity
function initCodeERC1967BeaconProxy(address beacon) internal pure returns (bytes memory c)
```
Returns the initialization code of the minimal ERC1967 beacon proxy.

## initCodeHashERC1967BeaconProxy(beacon)
```solidity
function initCodeHashERC1967BeaconProxy(address beacon) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the minimal ERC1967 beacon proxy.

## predictDeterministicAddressERC1967BeaconProxy(beacon, salt, deployer)
```solidity
function predictDeterministicAddressERC1967BeaconProxy(address beacon, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967 beacon proxy, with salt by deployer.

## deployERC1967BeaconProxy(beacon, args)
```solidity
function deployERC1967BeaconProxy(address beacon, bytes memory args) internal returns (address instance)
```
Deploys a minimal ERC1967 beacon proxy with args.

## deployERC1967BeaconProxy(value, beacon, args)
```solidity
function deployERC1967BeaconProxy(uint256 value, address beacon, bytes memory args) internal returns (address instance)
```
Deploys a minimal ERC1967 beacon proxy with args. Deposits value ETH during deployment.

## deployDeterministicERC1967BeaconProxy(beacon, args, salt)
```solidity
function deployDeterministicERC1967BeaconProxy(address beacon, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 beacon proxy with args and salt.

## deployDeterministicERC1967BeaconProxy(value, beacon, args, salt)
```solidity
function deployDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic minimal ERC1967 beacon proxy with args and salt. Deposits value ETH during deployment.

## createDeterministicERC1967BeaconProxy(beacon, args, salt)
```solidity
function createDeterministicERC1967BeaconProxy(address beacon, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 beacon proxy with args and salt. Does not revert if the proxy is already deployed.

## createDeterministicERC1967BeaconProxy(value, beacon, args, salt)
```solidity
function createDeterministicERC1967BeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic minimal ERC1967 beacon proxy with args and salt. Deposits value ETH during deployment. Does not revert if the proxy is already deployed.

## initCodeERC1967BeaconProxy(beacon, args)
```solidity
function initCodeERC1967BeaconProxy(address beacon, bytes memory args) internal pure returns (bytes memory c)
```
Returns the initialization code of the minimal ERC1967 beacon proxy with args.

## initCodeHashERC1967BeaconProxy(beacon, args)
```solidity
function initCodeHashERC1967BeaconProxy(address beacon, bytes memory args) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the minimal ERC1967 beacon proxy with args.

## predictDeterministicAddressERC1967BeaconProxy(beacon, args, salt, deployer)
```solidity
function predictDeterministicAddressERC1967BeaconProxy(address beacon, bytes memory args, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967 beacon proxy with args, with salt by deployer.

## argsOnERC1967BeaconProxy(instance)
```solidity
function argsOnERC1967BeaconProxy(address instance) internal view returns (bytes memory args)
```
Equivalent to argsOnERC1967BeaconProxy(instance, start, 2 ** 256 - 1).

## argsOnERC1967BeaconProxy(instance, start)
```solidity
function argsOnERC1967BeaconProxy(address instance, uint256 start) internal view returns (bytes memory args)
```
Returns a sliced portion of immutable arguments on the ERC1967 beacon proxy starting from a specific index.

## argsOnERC1967BeaconProxy(instance, start, end)
```solidity
function argsOnERC1967BeaconProxy(address instance, uint256 start, uint256 end) internal view returns (bytes memory args)
```
Returns a slice of the immutable arguments on the instance from start to end. The instance must be deployed via the ERC1967 beacon proxy with immutable args functions.

## deployERC1967IBeaconProxy(beacon)
```solidity
function deployERC1967IBeaconProxy(address beacon) internal returns (address instance)
```
Deploys an ERC1967I beacon proxy.

## deployERC1967IBeaconProxy(value, beacon)
```solidity
function deployERC1967IBeaconProxy(uint256 value, address beacon) internal returns (address instance)
```
Deploys an ERC1967I beacon proxy and deposits value ETH during deployment.

## deployDeterministicERC1967IBeaconProxy(beacon, salt)
```solidity
function deployDeterministicERC1967IBeaconProxy(address beacon, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I beacon proxy with salt.

## deployDeterministicERC1967IBeaconProxy(value, beacon, salt)
```solidity
function deployDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I beacon proxy with salt. Deposits value ETH during deployment.

## createDeterministicERC1967IBeaconProxy(beacon, salt)
```solidity
function createDeterministicERC1967IBeaconProxy(address beacon, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I beacon proxy with salt. Does not revert if the proxy is already deployed.

## createDeterministicERC1967IBeaconProxy(value, beacon, salt)
```solidity
function createDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I beacon proxy with salt. Deposits value ETH during deployment. Does not revert if the proxy is already deployed.

## initCodeERC1967IBeaconProxy(beacon)
```solidity
function initCodeERC1967IBeaconProxy(address beacon) internal pure returns (bytes memory c)
```
Returns the initialization code of the ERC1967I beacon proxy.

## initCodeHashERC1967IBeaconProxy(beacon)
```solidity
function initCodeHashERC1967IBeaconProxy(address beacon) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the ERC1967I beacon proxy.

## predictDeterministicAddressERC1967IBeaconProxy(beacon, salt, deployer)
```solidity
function predictDeterministicAddressERC1967IBeaconProxy(address beacon, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967I beacon proxy, with salt by deployer.

## deployERC1967IBeaconProxy(beacon, args)
```solidity
function deployERC1967IBeaconProxy(address beacon, bytes memory args) internal returns (address instance)
```
Deploys an ERC1967I beacon proxy with args.

## deployERC1967IBeaconProxy(value, beacon, args)
```solidity
function deployERC1967IBeaconProxy(uint256 value, address beacon, bytes memory args) internal returns (address instance)
```
Deploys an ERC1967I beacon proxy with args. Deposits value ETH during deployment.

## deployDeterministicERC1967IBeaconProxy(beacon, args, salt)
```solidity
function deployDeterministicERC1967IBeaconProxy(address beacon, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I beacon proxy with args and salt.

## deployDeterministicERC1967IBeaconProxy(value, beacon, args, salt)
```solidity
function deployDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt) internal returns (address instance)
```
Deploys a deterministic ERC1967I beacon proxy with args and salt. Deposits value ETH during deployment.

## createDeterministicERC1967IBeaconProxy(beacon, args, salt)
```solidity
function createDeterministicERC1967IBeaconProxy(address beacon, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I beacon proxy with args and salt. Does not revert if the proxy is already deployed.

## createDeterministicERC1967IBeaconProxy(value, beacon, args, salt)
```solidity
function createDeterministicERC1967IBeaconProxy(uint256 value, address beacon, bytes memory args, bytes32 salt) internal returns (bool alreadyDeployed, address instance)
```
Creates a deterministic ERC1967I beacon proxy with args and salt. Deposits value ETH during deployment. Does not revert if the proxy is already deployed.

## initCodeERC1967IBeaconProxy(beacon, args)
```solidity
function initCodeERC1967IBeaconProxy(address beacon, bytes memory args) internal pure returns (bytes memory c)
```
Returns the initialization code of the ERC1967I beacon proxy with args.

## initCodeHashERC1967IBeaconProxy(beacon, args)
```solidity
function initCodeHashERC1967IBeaconProxy(address beacon, bytes memory args) internal pure returns (bytes32 hash)
```
Returns the initialization code hash of the ERC1967I beacon proxy with args.

## predictDeterministicAddressERC1967IBeaconProxy(beacon, args, salt, deployer)
```solidity
function predictDeterministicAddressERC1967IBeaconProxy(address beacon, bytes memory args, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address of the ERC1967I beacon proxy with args, with salt by deployer.

## argsOnERC1967IBeaconProxy(instance)
```solidity
function argsOnERC1967IBeaconProxy(address instance) internal view returns (bytes memory args)
```
Equivalent to argsOnERC1967IBeaconProxy(instance, start, 2 ** 256 - 1).

## argsOnERC1967IBeaconProxy(instance, start)
```solidity
function argsOnERC1967IBeaconProxy(address instance, uint256 start) internal view returns (bytes memory args)
```
Returns a sliced portion of immutable arguments on the ERC1967I beacon proxy starting from a specific index.

## argsOnERC1967IBeaconProxy(instance, start, end)
```solidity
function argsOnERC1967IBeaconProxy(address instance, uint256 start, uint256 end) internal view returns (bytes memory args)
```
Returns a slice of the immutable arguments on the instance from start to end. The instance must be deployed via the ERC1967I beacon proxy with immutable args functions.

## implementationOf(instance)
```solidity
function implementationOf(address instance) internal view returns (address result)
```
Returns address(0) if the implementation address cannot be determined.

## predictDeterministicAddress(hash, salt, deployer)
```solidity
function predictDeterministicAddress(bytes32 hash, bytes32 salt, address deployer) internal pure returns (address predicted)
```
Returns the address when a contract with initialization code hash is deployed with salt by deployer.

## checkStartsWith(salt, by)
```solidity
function checkStartsWith(bytes32 salt, address by) internal pure
```
Requires that salt starts with either the zero address or by.

## argLoad(args, offset)
```solidity
function argLoad(bytes memory args, uint256 offset) internal pure returns (bytes32 result)
```
Returns the bytes32 at offset in args, without any bounds checks.