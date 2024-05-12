## Related code commits
- [Configure Runtime API and Chainspec for BABE](https://github.com/openguild-labs/substrate-npos/commit/fa0a4d6cf3c2148e9bc6469223307c100ab1549c)

## Additional dependencies
Below are mixes of core libraries and primitive libraries. To understand the library structure of Substrate. [Read this documentation](https://docs.substrate.io/build/libraries/)
| Crate name    | Description | Type |
| -------- | ------- | ---- |
| [sc-consensus-babe](https://docs.rs/sc-consensus-babe/latest/sc_consensus_babe/) | Subtrate core utilities for BABE | Core |
| [sc-consensus-epochs](https://docs.rs/sc-consensus-epochs/0.36.0/sc_consensus_epochs/index.html#) | Generic utilities for epoch-based consensus engines. | Core | 
| [sc-consensus-babe-rpc](https://crates.io/crates/sc-consensus-babe-rpc) | RPC api for babe. | Core |
| [sc-consensus-grandpa](https://docs.rs/sc-consensus-grandpa/0.22.0/sc_consensus_grandpa/index.html) | Integration of the GRANDPA finality gadget into substrate. | Core |
| [sp-consensus-grandpa](https://crates.io/crates/sp-consensus-grandpa) | Primitives for GRANDPA integration, suitable for WASM compilation. | Primitive |
| [sc_rpc_spec_v2](https://docs.rs/sc-rpc-spec-v2/latest/sc_rpc_spec_v2/index.html) | Substrate JSON-RPC interface v2. | Core |
| [sp_consensus](https://docs.rs/sp-consensus/0.35.0/sp_consensus/index.html) | Common utilities for building and using consensus engines in substrate. | Primitive |
| [sc_rpc_api](https://docs.rs/sc-rpc-api/latest/sc_rpc_api/) | A collection of RPC methods and subscriptions supported by all substrate clients. | Core |
| [sc_consensus_slots](https://paritytech.github.io/polkadot-sdk/master/sc_consensus_slots/index.html) | Some consensus algorithms have a concept of slots, which are intervals in time during which certain events can and/or must occur. This crate provides generic functionality for slots. | Core |
| [sp_transaction_storage_proof](https://docs.rs/sp-transaction-storage-proof/latest/sp_transaction_storage_proof/) | Storage proof primitives. Contains types and basic code to extract storage proofs for indexed transactions. | Primitive | 

## What is [Runtime API](https://docs.substrate.io/reference/runtime-apis/) in Substrate?
Substrate node consist of outer node services and a runtime and this separation of responsibilities is an important concept for designing Susbtrate-based chains and building upgradable logic. However, the outer node services and the runtime must communicate with each other to complete many critical operations, including reading and writing data and performing state transitions. The outer node services communicate with the runtime by calling runtime application programming interfaces to perform specific tasks.
- [How to add Custom RPC?](https://substrate.stackexchange.com/questions/5554/how-to-add-custom-rpcs)

## Configure collator key set
### Add BABE to the [SessionKeys](https://doc.deepernetwork.org/v3/concepts/session-keys/#:~:text=Substrate%20provides%20the%20Session%20pallet,used%20for%20their%20intended%20purpose.)
Substrate provides the [Session pallet](https://doc.deepernetwork.org/rustdocs/latest/pallet_session/index.html), which allows validators to manage their session keys.

Session keys are "hot keys" that are used by validators to sign consensus-related messages. 
- They are not meant to be used as account keys that control funds and should only be used for their intended purpose. 
- They can be changed regularly; your Controller only needs to create new session keys by signing a session's public key and broadcasting this certificate via an extrinsic. 
- Session keys are also defined generically and made concrete in the runtime.
```diff
impl_opaque_keys! {
    pub struct SessionKeys {
-        pub aura: Aura,
+        pub babe: Babe,
+        pub grandpa: Grandpa,
    }
}
```
You can declare any number of Session keys. The above code declares the BABE session key used in `pallet_session` because we need the validator to sign BABE consensus-related messages.

### Add Runtime API for BABE
We need to add additional [`sp_consensus_babe`](https://paritytech.github.io/polkadot-sdk/master/sp_consensus_babe/index.html) package to our runtime. This package contains the primitives types and utilities for the BABE consensus. 
```toml
sp-consensus-babe = { workspace = true }

[features]
std=[
	"sp-consensus-babe/std",
]
```
First, we implement the trait `BabeApi` for the `Runtime` struct with unimplemented function body. We will finish the implementation of these functions later with explanation.
```rs
 impl sp_consensus_babe::BabeApi<Block> for Runtime {
        fn configuration() -> sp_consensus_babe::BabeConfiguration {
            unimplemented!();
        }

        fn current_epoch_start() -> sp_consensus_babe::Slot {
            Babe::current_epoch_start()
        }

        fn current_epoch() -> sp_consensus_babe::Epoch {
            Babe::current_epoch()
        }

        fn next_epoch() -> sp_consensus_babe::Epoch {
            Babe::next_epoch()
        }

        fn generate_key_ownership_proof(
            _slot: sp_consensus_babe::Slot,
            authority_id: sp_consensus_babe::AuthorityId,
        ) -> Option<sp_consensus_babe::OpaqueKeyOwnershipProof> {
            unimplemented!();
        }

        fn submit_report_equivocation_unsigned_extrinsic(
            equivocation_proof: sp_consensus_babe::EquivocationProof<<Block as BlockT>::Header>,
            key_owner_proof: sp_consensus_babe::OpaqueKeyOwnershipProof,
        ) -> Option<()> {
            None
        }
    }
```
- [`sp_consensus_babe::OpaqueKeyOwnershipProof`](https://paritytech.github.io/polkadot-sdk/master/sp_consensus_babe/struct.OpaqueKeyOwnershipProof.html): An opaque type used to represent the key ownership proof at the runtime API boundary. The inner value is an encoded representation of the actual key ownership proof which will be parameterized when defining the runtime. At the runtime API boundary this type is unknown and as such we keep this opaque representation, implementors of the runtime API will have to make sure that all usages of OpaqueKeyOwnershipProof refer to the same type.
### Add Runtime API for Grandpa
```rs
impl sp_consensus_grandpa::GrandpaApi<Block> for Runtime {
        fn grandpa_authorities() -> sp_consensus_grandpa::AuthorityList {
            Grandpa::grandpa_authorities()
        }

        fn current_set_id() -> sp_consensus_grandpa::SetId {
            Grandpa::current_set_id()
        }

        fn submit_report_equivocation_unsigned_extrinsic(
            equivocation_proof: sp_consensus_grandpa::EquivocationProof<
                <Block as BlockT>::Hash,
                NumberFor<Block>,
            >,
            key_owner_proof: sp_consensus_grandpa::OpaqueKeyOwnershipProof,
        ) -> Option<()> {
            let key_owner_proof = key_owner_proof.decode()?;

            Grandpa::submit_unsigned_equivocation_report(
                equivocation_proof,
                key_owner_proof,
            )
        }

        fn generate_key_ownership_proof(
            _set_id: sp_consensus_grandpa::SetId,
            authority_id: GrandpaId,
        ) -> Option<sp_consensus_grandpa::OpaqueKeyOwnershipProof> {
            use codec::Encode;

            Historical::prove((sp_consensus_grandpa::KEY_TYPE, authority_id))
                .map(|p| p.encode())
                .map(sp_consensus_grandpa::OpaqueKeyOwnershipProof::new)
        }
    }
```

### Configure chain specification for BABE / GRANDPA collators
For now, we don't remove code related to AURA yet, we will work on it after BABE is successfully implemented in our Runtime and Node. It would be clearer if you visit the code directly to view the changes but here is some of the changes made to the `node/src/chain_spec.rs`
```diff
pub fn template_session_keys(
-    aura: AuraId,
+    babe: BabeId,
+    grandpa: GrandpaId,
) -> parachain_template_runtime::SessionKeys {
-    parachain_template_runtime::SessionKeys { aura: keys }
+    parachain_template_runtime::SessionKeys { babe, grandpa }
}

fn testnet_genesis(
-    invulnerables: Vec<(AccountId, AuraId)>,
+    invulnerables: Vec<(AccountId, BabeId, GrandpaId)>,
    endowed_accounts: Vec<AccountId>,
    root: AccountId,
    id: ParaId,
) -> serde_json::Value {...}
```
Learn more about [Setting up the Collator](https://hackmd.io/@s_iGZLIITG6WjSgnFX0pcg/the-collator-setup-guide).