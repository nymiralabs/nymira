# Attestation policy changelog

The policy (`attestation-policy.json`) says which NEAR AI deployments `nymirad` trusts. It is signed with the key in `policy-signer.pub`, and a build refuses a policy older than its `MIN_POLICY_VERSION`.

## Version 1 (2026-11-02)

First policy. Testnet.

- Accepts one model deployment and one gateway deployment: the Intel TDX measurements (`mr_td`, `rtmr0`, `rtmr1`, `rtmr2`), the OS image hash and the compose hash.
- The values were read from NEAR AI's live attestation endpoints on 2 November 2026 and signed as they were. They are not compared with a reference NEAR AI publishes (none is known), so the policy trusts what the gateway showed that day: trust on first use.
- TCB status must be `UpToDate`; GPU evidence is required.
- The signing key is a testnet key. A mainnet release gets its own key.

When NEAR AI deploys a new image or compose file, the new values are not in the policy and chats are refused until a new version is signed and shipped.

## Version 2

- The model entry lists a second compose hash, `a0e3c6f4...`, seen on 2 November 2026, 36 minutes after the first (`5f7ebd85...`), with the same signing key, OS image and Intel TDX measurements. Version 1 would have refused the deployment that produced the recorded `provider_tee` signature.
- Everything else is as in version 1. Clients refuse a policy under version 2.
- A test checks every recorded model report against this file, so a shipped policy that rejects evidence we already hold fails the build.


## Version 3

- The gateway entry lists a second compose hash, `c579aade...`, seen in NEAR AI's live gateway attestation on 4 November 2026. The OS image hash and the Intel TDX measurements (`mr_td`, `rtmr0`, `rtmr1`, `rtmr2`) are the same as for the first gateway hash (`f571e5da...`). The model entry is unchanged.
- Without it every chat is refused with `provenance.verification_failed`, because the gateway now runs this compose file.
- As in version 1, the hash is read from the live endpoint and not compared with a reference NEAR AI publishes (none is known): trust on first use.
- Clients refuse a policy under version 5 (`MIN_POLICY_VERSION`), so this version is no longer accepted.


## Version 4

- The policy pins the two NVIDIA intermediate certificates that sign the GPU attestation keys, so a client checks that a signing key's certificate chain reaches a pinned certificate.
- The pins are marked unverified: no NVIDIA documentation page lists their fingerprints.

## Version 5

- The gateway entry accepts any compose hash. The OS image hash and the Intel TDX measurements stay pinned, so a change of the gateway's compose file no longer refuses every chat.
- `MIN_POLICY_VERSION` is 5: clients refuse an older policy.

## Version 6

- The model entry lists a third compose hash, `e8416a02d6f7…`, seen in NEAR AI's live model attestation on 11 November 2026. The OS image hash and the Intel TDX measurements are the same as for the two earlier model hashes. Without it every chat on that deployment was refused with `deployment_rejected`.
- As before, the hash was read from the live endpoint and not compared with a reference NEAR AI publishes (none is known): trust on first use.
- Everything else is as in version 5. `MIN_POLICY_VERSION` stays 5.

## Version 7

- Lists the deployments seen in NEAR AI's live attestation on 11 November 2026 and not listed before: `e8416a02d6f7…` (model). The values were read from the live endpoint and not compared with a reference NEAR AI publishes (none is known): trust on first use.
- Everything else is as in version 6.

## Version 8

- Lists the deployments seen in NEAR AI's live attestation on 12 November 2026 and not listed before: `a7de0bba194b…` (model). The values were read from the live endpoint and not compared with a reference NEAR AI publishes (none is known): trust on first use.
- Everything else is as in version 7.

## Version 9

- Lists the deployments seen in NEAR AI's live attestation on 12 November 2026 and not listed before: `c900dc730466…` (model). The values were read from the live endpoint and not compared with a reference NEAR AI publishes (none is known): trust on first use.
- Everything else is as in version 8.

## Version 10

- Lists the deployments seen in NEAR AI's live attestation on 19 November 2026 and not listed before: `fb81c6f2c1ea…` (model). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 9.

## Version 11

- Lists the deployments seen in NEAR AI's live attestation on 20 November 2026 and not listed before: `e3902667a262…` (model). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 10.

## Version 12

- Lists the deployments seen in NEAR AI's live attestation on 20 November 2026 and not listed before: `e4b83d924284…` (model). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 11.

## Version 13

- Lists the deployments seen in NEAR AI's live attestation on 20 November 2026 and not listed before: `d7871cce53c0…` (model). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 12.

## Version 14

- Lists the deployments seen in NEAR AI's live attestation on 9 December 2026 and not listed before: `32e60a8437f1…` (model). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 13.

## Version 15

- Lists the deployments seen in NEAR AI's live attestation on 11 December 2026 and not listed before: `df993ef76aa1…` (gateway). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 14.

## Version 16

- Lists the deployments seen in NEAR AI's live attestation on 13 December 2026 and not listed before: `78550088315d…` (gateway). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 15.

## Version 17

- Lists the deployments seen in NEAR AI's live attestation on 15 December 2026 and not listed before: `c3044094e323…` (gateway). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 16.

## Version 18

- Lists the deployments seen in NEAR AI's live attestation on 17 December 2026 and not listed before: `f8d01d5b5d8b…` (gateway). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 17.

## Version 19

- Lists the deployments seen in NEAR AI's live attestation on 19 December 2026 and not listed before: `38f2b5bb0a6d…` (gateway). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 18.

## Version 20

- Lists the deployments seen in NEAR AI's live attestation on 23 December 2026 and not listed before: `13c4fa81a54f…` (model). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 19.

## Version 21

- Lists the deployments seen in NEAR AI's live attestation on 24 December 2026 and not listed before: `696db829bee3…` (model). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 20.

## Version 22

- Lists the deployments seen in NEAR AI's live attestation on 24 December 2026 and not listed before: `a01a501d51f8…` (gateway). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 21.

## Version 23

- Lists the deployments seen in NEAR AI's live attestation on 25 December 2026 and not listed before: `38d1e260b4dd…` (gateway). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 22.

## Version 24

- Lists the deployments seen in NEAR AI's live attestation on 29 December 2026 and not listed before: `efe336dd37af…` (gateway). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 23.

## Version 25

- Lists the deployments seen in NEAR AI's live attestation on 30 December 2026 and not listed before: `e3c3fa00bff8…` (gateway). Signed unattended from a fresh read in which every entry verified (Intel quote and an UpToDate TCB, nonce and signer binding, event log, compose file); NVIDIA's GPU verdict was not checked. No reference NEAR AI publishes for these values is known: they are accepted on the provider's word.
- Everything else is as in version 24.
