### Add Runtime API for BABE
We need to add additional package to our runtime.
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
### Configure chain specification for BABE collators
impl_opaque_keys! {
    pub struct SessionKeys {
        pub aura: Aura,
        pub babe: Babe,
    }
}