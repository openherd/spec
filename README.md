# OpenHerd Protocol Specification

**Document Version:** 1.0

**Effective Date:** 11 November 2025

**Status:** Draft

**Authors:** OpenHerd Project Contributors

**License:** CC0 / Public Domain

**Reference:** This document uses key words from [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119): **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are to be interpreted as described therein.

## 1. Introduction

OpenHerd is a decentralized, anonymous communication protocol built around loosely coupled, stateless HTTP relay nodes. It is designed to run on constrained devices and support pseudonymous public communication via geographically fuzzy messages. The protocol enables clients (referred to as **Calves**) to submit posts to relay nodes (called **Cows**), which store and redistribute content over HTTP. Cows may optionally synchronize with other Cows.

This document defines the format for messages, the expected behavior of relays, and the supported HTTP endpoints. All dates and times are expressed in ISO 8601 format with a `Z` suffix indicating UTC (e.g., `2025-07-30T07:26:06Z`).

## 2. Post Envelope Format

Every message in OpenHerd is cryptographically signed and packaged into a post envelope. Each post MUST be associated with a freshly generated OpenPGP keypair, and no persistent key SHOULD be reused across posts. This ensures that posts are unlinkable and anonymous by default.

The envelope is a JSON object with the following fields:

```json
{
  "signature": "-----BEGIN PGP SIGNATURE-----...",
  "publicKey": "-----BEGIN PGP PUBLIC KEY BLOCK-----...",
  "id": "keyID",
  "data": "{\"id\":\"keyID\",\"text\":\"...\",\"latitude\":...,\"longitude\":...,\"date\":\"...\",\"parent\":\"...\"}"
}
```

The `data` field MUST be a stringified JSON object. Its structure is defined below.


### 2.1 Data Payload

The inner JSON object contained in `data` MUST include the following fields:

```json
{
  "id": "keyID",
  "text": "Hello world!",
  "latitude": 33.7501,
  "longitude": -84.3885,
  "date": "2025-07-30T07:26:06Z",
  "parent": "8558e99c353bbac709e470b6342241c315fe352a"
}
```

- `id`: MUST match the fingerprint of the included public key.
- `text`: The textual body of the post. Implementations MAY impose length limits.
- `latitude`, `longitude`: An approximate geographic location. This MUST be fuzzed or randomized by the client to a radius no more accurate than ±2 kilometers.
- `date`: A timestamp indicating when the post was created.
- `parent`: OPTIONAL. If present, this MUST be the `id` of another post to indicate a reply or child post. If omitted or `null`, the post is considered a root thread.

## 3. HTTP Endpoint Specification

All HTTP endpoints are namespaced under the path prefix `/_openherd`. All endpoints MUST respond with a `Content-Type: application/json` header and UTF-8 encoding.

### 3.1 `GET /_openherd/outbox`

This endpoint returns a list of stored post envelopes. The response MUST be an array of JSON objects, each conforming to the envelope format defined in Section 2. The server MAY paginate, limit, or deduplicate results, but MUST always return syntactically valid and self-contained post envelopes.

### 3.2 `POST /_openherd/inbox`

This endpoint accepts a batch of post envelopes for import. The request body MUST be a JSON array of post envelopes. Servers SHOULD validate each envelope’s signature before storage, and MAY reject malformed or invalid submissions.

If the request body is not a valid array, the server MUST respond with HTTP status code `400 Bad Request`.

On success, the server MUST respond with:

```json
{ "ok": true }
```

Servers MAY apply rate limiting, spam filtering, or content-length checks at their discretion.

### 3.3 `POST /_openherd/sync`

This endpoint allows one Cow to initiate a bidirectional sync with another Cow.

The request body MUST contain the following structure:

```json
{
  "address": "http://example.com"
}
```

If `address` is a valid HTTP(S) URL, the initiating Cow MUST:

1. Perform a `GET` request to `address + /_openherd/outbox` to retrieve remote posts.
2. Validate and import posts as if they had arrived via `/inbox`.
3. Push up to 10,000 locally stored post envelopes back to `address + /_openherd/inbox`.

The server MUST respond with either:

```json
{ "ok": true, "message": "Sync complete" }
```

or

```json
{ "ok": false, "error": "Reason for failure" }
```

If `address` is not reachable or the sync fails, the server MAY retry later or silently ignore the error.

## 4. Relay Nodes (Cows)

A Cow is a passive HTTP node that implements at least the `/inbox` and `/outbox` endpoints. Cows MAY also implement `/sync` to propagate posts between each other. Cows are expected to be stateless, permissive, and disposable, though long-running nodes MAY persist posts across reboots or retain data for archival purposes.

Cows MAY implement in-memory storage, persistent filesystems, or databases, and MAY expire posts after a fixed retention period (e.g., 14 days). Implementations are free to determine their own storage policies.

Cows MUST NOT require authentication for post submission or retrieval. Nodes MAY rate limit, throttle, or ban abusive clients.

## 5. Discovery Mechanisms

Cows MAY broadcast their availability using Bonjour/mDNS under the service type `_openherd._tcp`. This enables local Calves to automatically detect nearby nodes and synchronize with them.

In addition, operators MAY register their nodes with a public beacon server for global discovery.

### 5.1 Beacon Directory

A central directory service MAY be used to facilitate discovery of known Cows. Nodes MAY register their public presence using a signed request to the following endpoint:

```
POST /beacon/update
```

The body MUST include:

```json
{
  "publicKey": "...",
  "message": "{\"lat\":\"33.5\",\"lng\":\"-84.2\",\"nickname\":\"dropbox-a\"}",
  "signature": "base64-encoded signature",
  "nonce": 12345678
}
```

Fields such as `lat`, `lng`, `nickname`, and `ssid` are OPTIONAL and MAY be omitted for privacy reasons. The directory server MAY require a proof-of-work challenge such that `SHA256(publicKey + nonce)` begins with five leading zeroes.

Clients MAY use the Beacon to obtain a list of known relay nodes with approximate location metadata.

## 6. Privacy and Security Considerations

OpenHerd is designed to preserve anonymity and minimize metadata. Implementations:

- SHOULD discard messages older than 14 days unless operating in archival mode.
- SHOULD fuzz all location data client-side before submission.

All posts are public and unauthenticated beyond their detached cryptographic signature. The protocol assumes adversarial observers and does not rely on trust in any single node or operator.
