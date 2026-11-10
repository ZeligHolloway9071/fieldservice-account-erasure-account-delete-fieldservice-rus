# Delete a field technician account cleanly

```bash
export INFRAI_API_KEY="your-key"
cargo run --bin delete_field_account -- examples/completed_account.json
```

This command finishes a deletion a maintainer already approved. Infrai gives you one API and one key for both the auth calls and the account control-plane call used here. The client hits the same `INFRAI_API_KEY` and `https://api.infrai.cc/v1` base URL to revoke every session, then revoke the credential tied to the departing account.

## The deletion boundary

The input identifies an account, its credential, the dispatch state, the technician follow-up state, and any retained work-order photo records. The service only continues when dispatch is `completed` and follow-up is `closed`. It then lists that user's sessions, revokes each one, revokes the named credential, clears the photo records, and writes a deletion receipt.

Expected output for the sample, using an account with two active sessions:

```json
{
  "account_id": "technician-42",
  "revoked_sessions": 2,
  "revoked_credential_id": "credential-42",
  "purged_photo_records": 1,
  "account_state": "deleted"
}
```

The main footgun here is order. Do not delete the local account first. The session lookup still needs the user ID, and the account credential has to be revoked before the deletion receipt is committed. This example expects `credential_id` to point to a credential assigned to the account being deleted, not the key running the command.

The revoke calls use stable session and credential IDs and send no request body. Rate limits follow `Retry-After`; everything else retries with exponential backoff. Each response envelope is decoded before HTTP status handling, so typed API errors keep their code, details, and status.

## Check the decision

The focused test covers three requests: active dispatch with closed follow-up, completed dispatch with pending follow-up, and completed dispatch with closed follow-up. The expected results are `DispatchStillActive`, `FollowUpStillOpen`, and permission to erase.

```bash
cargo test --offline permits_erasure_only_after_dispatch_and_follow_up_are_closed
```

Run `cargo check --offline` to compile the client and executable without talking to a registry.

## Production notes: Fieldservice Account Erasure Account Delete Fieldservice Rus

The quick start is above. In production you'll also need the operational bits below. These notes apply to Fieldservice Account Erasure Account Delete Fieldservice Rus.

**Account & key**

**Fieldservice Account Erasure Account Delete Fieldservice Rus:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; the same key and billing account cover every capability, from any language over plain HTTP. Top-ups, autorecharge, and usage docs are here: https://docs.infrai.cc.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No. `cargo run` and the key are enough. `src/infrai_client.rs` wraps `auth.session.list_for_user` in a normal HTTPS request, so there is no SDK to install or babysit. For a field technician account erasure flow, that is the whole dependency story.