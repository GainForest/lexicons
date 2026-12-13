# ATProto Lexicons

This repository contains ATProto lexicon schemas developed by GainForest for environmental impact tracking, biodiversity data, and decentralized public goods.

These lexicons are part of the broader **Hypersphere ecosystem** - an open AT Protocol infrastructure for impact data.

## Related Services

| Component | Description | URL |
|-----------|-------------|-----|
| **Hypergoat** | AT Protocol AppView - indexes lexicons and exposes them via GraphQL | [hypergoat.vercel.app](https://hypergoat.vercel.app) |
| **Impact Indexer** | Data explorer and real-time visualization | [impactindexer.org](https://impactindexer.org) |
| **Governance** | Feature requests and Lexicon Indexing Requests (LIRs) | [hypercollective](https://tangled.org/gainforest.earth/hypercollective) |

## Structure

```
docs/                   # Data model guides and workflow documentation
  audiomoth.md          # Passive acoustic monitoring (AudioMoth) data model guide
  layers.md             # Layer and layer group data model guide
lexicons/
  app/
    bsky/
      richtext/         # Bluesky richtext facet (for compatibility)
    gainforest/
      asset/            # Generic durable asset/blob anchor records
      ac/               # Audiovisual Core (TDWG AC-aligned) media records
      common/           # Shared definitions (blobs, images, URIs)
      dwc/              # Darwin Core biodiversity records
      evaluator/        # Decentralized evaluator services
      funding/          # Donation configuration, and outside funding programmes and their calls
      gbif/             # GBIF-aligned dataset records
      link/             # Wallet and identity link records
      organization/     # Organization-related schemas
        layer.json       # Atomic map layer definitions
        layerGroup.json  # Named monitored areas grouping repeat captures
        observations/   # Observation records (dendogram, fauna, flora, trees)
        predictions/    # Prediction records (fauna, flora)
  com/
    atproto/
      repo/             # Standard ATProto references
  org/
    impactindexer/
      review/           # Review system (comments, likes) for AT-Proto entities
  pub/
    leaflet/            # Leaflet document schemas
      blocks/           # Content block types (text, image, code, etc.)
      pages/            # Page/document compositions
      richtext/         # Rich text annotations (facets)
```

## Namespaces

### `app.gainforest.common`

Shared type definitions used across other lexicons:

- `richtext` - Rich text object with text and optional facets for formatting
- `uri` - Object containing a URI reference
- `smallBlob` / `largeBlob` - Generic blob references (10MB / 100MB)
- `smallImage` / `largeImage` - Image blobs (5MB / 10MB, JPEG/PNG/WebP)
- `indexedOrganization` - Organization identity object

### `app.gainforest.asset`

Generic durable asset records for uploaded files that need to persist while awaiting final attachment.

- `asset.file` - Generic blob anchor record with optional `tags`

### `app.gainforest.ac`

Audiovisual Core (AC) aligned media and deployment records, based on the [TDWG Audiovisual Core standard](https://ac.tdwg.org/) (formerly Audubon Core — same standard, same `ac:` abbreviation). Handles biodiversity-related media resources and the passive acoustic monitoring devices that produce them.

| Lexicon | Type | Description |
|---------|------|-------------|
| `ac.multimedia` | record | Generic media record (image, audio, video) linked to a `dwc.occurrence` as evidence. Minimal Dublin Core-style metadata. |
| `ac.audio` | record | Audio recording with full technical metadata (codec, sample rate, frequency bounds, filters). Links to an occurrence and a deployment. |
| `ac.deployment` | record | Passive acoustic monitoring device deployment (AudioMoth, Song Meter, Swift, etc.). Captures device config, location, duty cycle, and deployment period. |

**Relationships:**
- One `ac.deployment` → many `ac.audio` recordings (via `deploymentRef`)
- One `ac.audio` → one `dwc.occurrence` (via `occurrenceRef`, when a species is detected)
- One `ac.deployment` → one `dwc.event` (via `eventRef`, for the broader survey context)

See [`docs/audiomoth.md`](docs/audiomoth.md) for a complete guide to the passive acoustic monitoring data model, field mapping, and workflow examples.

### `app.gainforest.dwc`

Darwin Core (DwC) aligned biodiversity records following the [TDWG Simple Darwin Core standard](https://dwc.tdwg.org/simple/). Uses a star-schema pattern where occurrences reference shared events.

| Lexicon | Type | Description |
|---------|------|-------------|
| `dwc.defs` | defs | Shared types: geolocation, taxonIdentification, enums (basisOfRecord, sex, taxonRank, etc.) |
| `dwc.event` | record | Sampling/collecting event with location, protocol, and effort metadata |
| `dwc.occurrence` | record | Single organism observation at a place and time |
| `dwc.measurement` | record | MeasurementOrFact extension linked to an occurrence (DBH, height, etc.) |

**Relationships:**
- Multiple `occurrence` records can reference one `event` via `eventRef` (AT-URI)
- Multiple `measurement` records can reference one `occurrence` via `occurrenceRef` (AT-URI)

### `app.gainforest.funding`

Donation configuration, and outside funding that organisations can apply to:

- `funding.config` - Donation settings for a record, including receiving wallet reference, fundraising goal, and donation limits
- `funding.program` - A standing source of outside funding that organisations can apply to: who pays, for what, for whom, and what applying takes. Each stated fact carries the page it was read from, the exact words and the day. The record key is a short readable name
- `funding.call` - One round of applications to a programme, with its status, opening day and deadline. A round is never reused for the next one
- `funding.defs` - Shared parts of the two: evidence, amount, geography, eligibility rule, deadline, and the credit for records made from someone else's open data

### `app.gainforest.gbif`

GBIF-aligned dataset metadata:

- `gbif.dataset` - Dataset-level metadata for biodiversity data publication and exchange

### `app.gainforest.link`

Identity and wallet link records:

- `link.evm` - Verifiable link between an ATProto DID and an EVM wallet address with user proof and platform attestation

### `app.gainforest.evaluator`

Decentralized evaluator services for attaching structured, typed evaluation data to records. A more sophisticated evolution of the [Bluesky labeler pattern](https://docs.bsky.app/docs/advanced-guides/moderation) -- instead of string labels, evaluators produce typed results with confidence scores and method provenance.

| Lexicon | Type | Description |
|---------|------|-------------|
| `evaluator.defs` | defs | Shared types: subjectRef, methodInfo, candidateTaxon, qualityFlag, derivedMeasurement, soundShare, soundTimeline, and result types (speciesId, dataQuality, verification, classification, measurement, bioacoustics, deforestation, carbonEstimation, audioQuality, imageQuality) |
| `evaluator.service` | record | Declaration record (rkey `self`) registering an account as an evaluator with policies, supported types, and subject collections |
| `evaluator.evaluation` | record | Evaluation result published by an evaluator — typed result union, confidence, method provenance, negation/supersedes versioning |
| `evaluator.subscription` | record | User subscribes to an evaluator — published in user's own repo, with optional collection/type filters |

**Discovery:** Uses ATProto-native HTTP header injection (like labelers):
- Client sends `atproto-accept-evaluators: did:plc:eval1,did:plc:eval2`
- AppView attaches matching evaluations inline in responses under an `evaluations` key
- AppView responds with `atproto-content-evaluators` header confirming resolved evaluators

**Processing:** Evaluators watch the Jetstream firehose for subscriber records and matching subject collections, then publish evaluation records to their own repo.

**Result types:** `speciesIdResult` (ranked candidate taxa), `dataQualityResult` (per-field quality flags), `verificationResult` (expert confirm/reject), `classificationResult` (generic categories), `measurementResult` (derived measurements), `bioacousticsResult` (species detections in audio), `deforestationResult` (land-use change), `carbonEstimationResult` (carbon stock or sequestration), `audioQualityResult` (what a recording contains and how well it was recorded), `imageQualityResult` (what a photo shows and how good it is as evidence).

**Audio and image quality:** both describe one record on its own. `audioQualityResult` gives the share of a recording per kind of sound (`soundShare`: wildlife, hiss, voice, wind, rain, engines), the main sound second by second (`soundTimeline`), two scores, a grade, technical flags and the signal measurements behind them. `imageQualityResult` gives what the photo shows (`candidateTaxon`), whether that fits the name on the record, what kind of image it is, where and in what state the organism is, and technical and evidence scores. Anything that compares records with each other (copies, bursts, round rules) is left out on purpose.

**Extending with new result types:**

1. **Experimental** — Use the `dynamicProperties` field (JSON string) on the evaluation record to prototype new result structures without any schema change. Omit `result` and put your data in `dynamicProperties`:
   ```json
   {
     "evaluationType": "my-new-type",
     "dynamicProperties": "{\"myField\": \"value\", \"score\": 42}",
     "confidence": 850,
     "createdAt": "2025-01-25T00:00:00.000Z"
   }
   ```

2. **Formal** — Once the type stabilizes, define it in `evaluator/defs.json` and add its ref to the `result` union in `evaluator/evaluation.json`, then re-publish with `goat lex publish --update`. ATProto unions are open by default, so existing clients that don't recognize the new `$type` will skip it gracefully.

### `app.gainforest.organization`

Organization profiles, site configurations, and biodiversity data:

- `info` - Organization profile information
- `defaultSite` - Default site configuration
- `layer` - Atomic map layer definitions. Capture-derived layers should set `capturedAt` and `bounds`; repeat captures of a monitored area also set `groupRef`.
- `layerGroup` - A named area monitored over time. Holds no member list — layers join it via `groupRef`, and two or more distinct capture days make it a change-over-time series.
- `getIndexedOrganizations` - Query for indexed organizations
- `observations/` - Observation records (dendogram, fauna, flora, measuredTreesCluster)
- `predictions/` - Prediction records (fauna, flora)

### `pub.leaflet`

Leaflet document schemas for structured content authoring:

- **blocks/** - Content block types: text, header, image, code, math, blockquote, iframe, button, poll, page, bskyPost, horizontalRule, unorderedList, website
- **pages/** - Document compositions (`linearDocument` - ordered sequence of blocks with alignment)
- **richtext/** - Text annotation via facets (bold, italic, underline, strikethrough, code, highlight, links, mentions)

### `com.atproto.repo`

Standard ATProto strong reference type (`strongRef`).

### `org.impactindexer.review`

Review system for AT-Proto entities, enabling comments and likes on records, users, PDSes, and lexicons. Used by [Impact Indexer](https://impactindexer.org) to provide community feedback and engagement.

| Lexicon | Type | Description |
|---------|------|-------------|
| `review.defs` | defs | Shared types: `subjectRef` (URI + type + optional CID), `subjectType` enum (record, user, pds, lexicon) |
| `review.comment` | record | Text comment on a subject with optional threaded replies |
| `review.like` | record | Like on a subject (one per user per subject) |

**Subject Types:**
- `record` - AT-URI of a specific record (`at://did/collection/rkey`)
- `user` - DID of a user (`did:plc:xxx`)
- `pds` - Hostname of a PDS (`example.com`)
- `lexicon` - NSID of a lexicon (`app.bsky.feed.post`)

## Publishing Lexicons

### Prerequisites

1. **Install goat** - The AT Protocol CLI tool:
   ```bash
   # macOS
   brew install goat
   
   # Or build from source
   go install github.com/bluesky-social/goat@latest
   ```

2. **Login to your ATProto account**:
   ```bash
   goat account login -u your-handle.bsky.social -p your-app-password
   ```
   > Use an [app password](https://bsky.app/settings/app-passwords), not your main password.

### Step 1: Configure DNS

Each lexicon namespace requires a DNS TXT record to prove ownership. The record maps the namespace to your account's DID.

**Find your DID:**
```bash
goat resolve your-handle.bsky.social
```

**Add DNS TXT records** for each NSID group (first 3 segments of the NSID):

| NSID Pattern | DNS Record | Value |
|--------------|------------|-------|
| `app.gainforest.ac.*` | `_lexicon.ac.gainforest.app` | `did=did:plc:xxxxx` |
| `app.gainforest.asset.*` | `_lexicon.asset.gainforest.app` | `did=did:plc:xxxxx` |
| `app.gainforest.common.*` | `_lexicon.common.gainforest.app` | `did=did:plc:xxxxx` |
| `app.gainforest.dwc.*` | `_lexicon.dwc.gainforest.app` | `did=did:plc:xxxxx` |
| `app.gainforest.evaluator.*` | `_lexicon.evaluator.gainforest.app` | `did=did:plc:xxxxx` |
| `app.gainforest.funding.*` | `_lexicon.funding.gainforest.app` | `did=did:plc:xxxxx` |
| `app.gainforest.gbif.*` | `_lexicon.gbif.gainforest.app` | `did=did:plc:xxxxx` |
| `app.gainforest.link.*` | `_lexicon.link.gainforest.app` | `did=did:plc:xxxxx` |
| `app.gainforest.organization.*` | `_lexicon.organization.gainforest.app` | `did=did:plc:xxxxx` |
| `app.gainforest.organization.observations.*` | `_lexicon.observations.organization.gainforest.app` | `did=did:plc:xxxxx` |
| `app.gainforest.organization.predictions.*` | `_lexicon.predictions.organization.gainforest.app` | `did=did:plc:xxxxx` |
| `org.impactindexer.review.*` | `_lexicon.review.impactindexer.org` | `did=did:plc:xxxxx` |
| `pub.leaflet.blocks.*` | `_lexicon.blocks.leaflet.pub` | `did=did:plc:xxxxx` |
| `pub.leaflet.pages.*` | `_lexicon.pages.leaflet.pub` | `did=did:plc:xxxxx` |
| `pub.leaflet.richtext.*` | `_lexicon.richtext.leaflet.pub` | `did=did:plc:xxxxx` |

**DNS Provider Notes:**
- In most DNS providers, enter only the subdomain part (e.g., `_lexicon.common` for Namecheap)
- The domain is reversed from the NSID (e.g., `app.gainforest.common` → `common.gainforest.app`)
- DNS propagation can take 5-30 minutes

### Step 2: Verify DNS Configuration

```bash
# Check if DNS records are configured correctly
goat lex check-dns

# Or check specific lexicons
goat lex check-dns lexicons/app/gainforest/
```

You can also verify manually:
```bash
dig TXT _lexicon.organization.gainforest.app +short
# Should return: "did=did:plc:xxxxx"
```

### Step 3: Lint Lexicons

Before publishing, validate your lexicon schemas:

```bash
goat lex lint

# Or lint specific files
goat lex lint lexicons/app/gainforest/
```

### Step 4: Check Status

See which lexicons are new, modified, or already published:

```bash
goat lex status
```

**Status indicators:**
- `🟢` - New (not yet published)
- `🟠` - Already published (no changes)
- `🟣` - Updated (will be modified)

### Step 5: Publish

```bash
# Publish all lexicons
goat lex publish

# Publish specific namespace
goat lex publish lexicons/app/gainforest/

# Skip DNS check (if DNS is configured but not yet propagated)
goat lex publish --skip-dns-check

# Update existing lexicons
goat lex publish --update
```

**Publish indicators:**
- `🟢` - Successfully published (new)
- `🟣` - Successfully updated
- `🟠` - Skipped (already exists, use `--update` to modify)
- `⭕` - Skipped (DNS not configured for this namespace)

## Verifying Published Lexicons

After publishing, verify your lexicons are accessible:

```bash
# List all lexicon schemas in your account
goat ls -c your-handle.bsky.social | grep lexicon

# Fetch a specific lexicon
goat get at://your-handle.bsky.social/com.atproto.lexicon.schema/app.gainforest.organization.info
```

## Creating New Lexicons

1. **Create from template:**
   ```bash
   goat lex new record app.gainforest.myfeature.myrecord
   ```

2. **Edit the generated file** at `lexicons/app/gainforest/myfeature/myrecord.json`

3. **Lint, check DNS, and publish** as described above.

## Lexicon Types

- **record** - Data stored in user repositories (most common)
- **query** - Read-only API endpoint
- **procedure** - Write API endpoint
- **subscription** - Real-time event stream

## Documentation

- [`docs/audiomoth.md`](docs/audiomoth.md) — Passive acoustic monitoring data model: AudioMoth workflow, lexicon relationships, field mapping
- [`docs/layers.md`](docs/layers.md) — Layer and layer group model: monitored areas, append-only membership, and change-over-time series

## Resources

- [ATProto Lexicon Specification](https://atproto.com/specs/lexicon)
- [goat CLI Documentation](https://github.com/bluesky-social/goat)
- [Lexicon Examples](https://github.com/bluesky-social/atproto/tree/main/lexicons)
- [Darwin Core Standard](https://dwc.tdwg.org/)
- [Simple Darwin Core](https://dwc.tdwg.org/simple/)
- [GBIF Backbone Taxonomy](https://www.gbif.org/dataset/d7dddbf4-2cf0-4f39-9b2a-bb099caae36c)
- [TDWG Audiovisual Core Standard](https://ac.tdwg.org/)
- [AudioMoth](https://www.openacousticdevices.info/audiomoth)
