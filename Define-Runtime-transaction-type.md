A definition of types required to submit transactions from within the runtime. [`UnCheckedExtrinsic`](https://paritytech.github.io/substrate/master/sp_runtime/generic/struct.UncheckedExtrinsic.html) is an extrinsic right from the external world. This is unchecked and so can contain a signature. More information and examples for the `SendTransactionTypes` can be found in [Add offchain worker - Substrate official documentation](https://docs.substrate.io/tutorials/build-application-logic/add-offchain-workers/).
```rust
// https://crates.parity.io/frame_system/offchain/trait.SendTransactionTypes.html
impl<C> frame_system::offchain::SendTransactionTypes<C> for Runtime
where
    RuntimeCall: From<C>,
{
    // The runtime expects the UncheckedExtrinsic type
    // https://paritytech.github.io/substrate/master/sp_runtime/generic/struct.UncheckedExtrinsic.html
    type Extrinsic = UncheckedExtrinsic;
    type OverarchingCall = RuntimeCall;
}
```