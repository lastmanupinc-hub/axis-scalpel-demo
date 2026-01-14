# AXIS-Scalpel API Reference

Complete specification of file formats and data structures.

## File Formats Overview

| Format | Extension | Purpose | Schema |
|--------|-----------|---------|--------|
| Scenario | `.json` | Training scenario definition | [scenario.schema.json](../schemas/scenario.schema.json) |
| PCE Policy | `.json` | Safety boundary configuration | TBD |
| World | `.world` | 3D environment geometry | Proprietary |
| AXP Package | `.axp` | Bundled scenario + assets | ZIP archive |
| Event Ledger | `.ndjson` | Execution event log | Newline-delimited JSON |
| Evidence Bundle | Directory | Complete evidence artifacts | See Evidence Structure |

## Scenario Format

### Required Fields

```typescript
interface Scenario {
  scenario_id: string;        // ^[a-z0-9_-]+$
  version: string;            // Semantic version (1.0.0)
  metadata: ScenarioMetadata;
  environment: Environment;
  training_objectives: Objective[];
  pce_policy_ref?: string;
}

interface ScenarioMetadata {
  title: string;
  description?: string;
  author: string;
  created_at: string;         // ISO 8601
  tags?: string[];
}

interface Environment {
  world_ref: string;
  physics_model: 'rigid_v1' | 'soft_body_v1' | 'fluid_v1';
  initial_state?: object;
}

interface Objective {
  objective_id: string;
  type: 'completion' | 'accuracy' | 'time' | 'safety';
  criteria: object;
}
```

### Example

See [examples/sample-scenario.json](../examples/sample-scenario.json)

## PCE Policy Format

### Structure

```typescript
interface PCEPolicy {
  pce_policy_id: string;
  version: string;
  description?: string;
  spatial_constraints: SpatialConstraints;
  temporal_constraints: TemporalConstraints;
  force_constraints: ForceConstraints;
  authority_constraints: AuthorityConstraints;
  fidelity_constraints: FidelityConstraints;
}

interface SpatialConstraints {
  work_envelope: {
    type: 'box' | 'sphere' | 'cylinder';
    center: [number, number, number];
    dimensions?: [number, number, number];  // for box
    radius?: number;                        // for sphere
    units: 'meters';
    violation_action: 'refuse' | 'warn';
  };
  collision_exclusion_zones?: ExclusionZone[];
}

interface TemporalConstraints {
  max_velocity: {
    linear_m_per_s: number;
    angular_rad_per_s: number;
    violation_action: 'refuse' | 'warn';
  };
  max_acceleration: {
    linear_m_per_s2: number;
    angular_rad_per_s2: number;
    violation_action: 'refuse' | 'warn';
  };
  session_timeout_seconds?: number;
}

interface ForceConstraints {
  max_contact_force_newtons: number;
  max_tissue_deformation_mm?: number;
  violation_action: 'refuse' | 'warn';
}

interface AuthorityConstraints {
  allowed_operations: string[];
  refused_operations: string[];
}

interface FidelityConstraints {
  min_frame_rate_hz: number;
  physics_timestep_ms: number;
  collision_detection: 'discrete' | 'continuous';
}
```

### Example

See [examples/pce-policy-example.json](../examples/pce-policy-example.json)

## Event Ledger Format (NDJSON)

Each line is a JSON object representing one event:

```typescript
interface LedgerEvent {
  timestamp: string;           // ISO 8601
  frame: number;               // Simulation frame number
  event_type: string;          // Event category
  event_id: string;            // Unique event identifier
  data: object;                // Event-specific data
  provenance?: {
    artifact_id: string;
    content_hash: string;
  };
}
```

### Event Types

| event_type | Description | Example data |
|------------|-------------|--------------|
| `session_start` | Training session begins | `{scenario_id, operator_id}` |
| `session_end` | Training session completes | `{reason, duration_seconds}` |
| `objective_achieved` | Training objective met | `{objective_id, metrics}` |
| `refusal` | Safety boundary violated | `{refusal_code, description}` |
| `state_change` | Simulation state update | `{entity_id, new_state}` |
| `user_action` | Operator input | `{action_type, parameters}` |

### Example Events

```json
{"timestamp":"2026-01-14T12:00:00Z","frame":0,"event_type":"session_start","event_id":"evt_001","data":{"scenario_id":"surgical_suturing_basic_001","operator_id":"user_12345"}}
{"timestamp":"2026-01-14T12:00:01Z","frame":60,"event_type":"user_action","event_id":"evt_002","data":{"action_type":"grasp","tool":"needle_driver","force":2.5}}
{"timestamp":"2026-01-14T12:02:15Z","frame":8100,"event_type":"refusal","event_id":"evt_142","data":{"refusal_code":"R12","description":"Silent approximation in physics"}}
```

## Refusal Log Format (NDJSON)

Subset of events with `event_type="refusal"`:

```typescript
interface RefusalEvent {
  timestamp: string;
  frame: number;
  refusal_code: string;        // R1-R12
  description: string;
  severity: 'error' | 'warning';
  context?: {
    attempted_operation?: string;
    violating_parameter?: string;
    threshold_value?: number;
    actual_value?: number;
  };
}
```

### Refusal Codes

| Code | Name | Description |
|------|------|-------------|
| R1-R6 | Reserved | Core refusal conditions |
| R7 | Silent Optimization | Optimization without audit trail |
| R9 | Unauthorized Modification | Artifact change without version bump |
| R10 | Unauthorized Deletion | Artifact deletion without deprecation |
| R11 | Hidden Configuration | Undisclosed configuration parameter |
| R12 | Silent Approximation | Approximation in deterministic calculation |

## Replay Proof Format

```typescript
interface ReplayProof {
  proof_version: string;
  original_execution: {
    session_id: string;
    started_at: string;
    completed_at: string;
    determinism_hash: string;   // SHA-256 of final state
    frame_count: number;
  };
  replay_validations: ReplayRun[];
  verdict: 'deterministic' | 'non_deterministic';
}

interface ReplayRun {
  run_id: string;
  replayed_at: string;
  determinism_hash: string;
  frame_count: number;
  hash_matches: boolean;
  divergence_frame?: number;   // First frame where hashes differ
}
```

### Example

```json
{
  "proof_version": "1.0.0",
  "original_execution": {
    "session_id": "sess_20260114_120000_abc123",
    "started_at": "2026-01-14T12:00:00Z",
    "completed_at": "2026-01-14T12:05:23Z",
    "determinism_hash": "sha256:e5f6g7h8...",
    "frame_count": 19380
  },
  "replay_validations": [
    {
      "run_id": "replay_001",
      "replayed_at": "2026-01-14T12:10:00Z",
      "determinism_hash": "sha256:e5f6g7h8...",
      "frame_count": 19380,
      "hash_matches": true
    }
  ],
  "verdict": "deterministic"
}
```

## Evidence Bundle Structure

Directory containing all evidence artifacts:

```
evidence_bundle/
├── evidence_manifest.json   # Inventory of all files
├── ledger.ndjson           # Complete event log
├── refusals.ndjson         # Refusal-only events
├── replay_proof.json       # Determinism verification
├── report.json             # Session summary
└── evidence.sig            # Ed25519 signature
```

### Manifest Format

```typescript
interface EvidenceManifest {
  manifest_version: string;
  session_id: string;
  created_at: string;
  files: FileEntry[];
  signature: {
    algorithm: 'ed25519';
    public_key_fingerprint: string;
    signature_base64: string;
  };
}

interface FileEntry {
  filename: string;
  size_bytes: number;
  checksum: string;           // SHA-256
  content_type: string;
}
```

## AXP Package Format

ZIP archive with specific structure:

```
training_scenario.axp (ZIP)
├── manifest.json           # Package metadata
├── scenario.json           # Training scenario
├── world.world             # 3D environment
├── policies/
│   └── pce.json           # Safety policy
├── scripts/               # Optional training scripts
│   └── run_script.json
└── assets/                # Optional additional files
    └── textures/
```

### Manifest Structure

```typescript
interface AXPManifest {
  axp_version: string;
  scenario_id: string;
  version: string;
  created_at: string;
  files: {
    scenario: string;        // Path to scenario.json
    world: string;           // Path to .world file
    pce_policy: string;      // Path to PCE policy
  };
  checksums: {
    [filename: string]: string;  // SHA-256 for each file
  };
}
```

## Cryptographic Signature

All evidence bundles are signed using Ed25519:

```typescript
interface Signature {
  algorithm: 'ed25519';
  signed_data_hash: string;    // SHA-256 of manifest
  public_key_fingerprint: string;
  signature_base64: string;
  signed_at: string;           // ISO 8601
}
```

### Verification Process

1. Hash the evidence manifest → `H1`
2. Verify `signature_base64` against `H1` using public key
3. Verify each file checksum matches manifest
4. Confirm all files present

## Timestamps

All timestamps use **ISO 8601** format in **UTC**:

```
2026-01-14T12:00:00Z
```

## Hashing

All content hashes use **SHA-256** with hex encoding:

```
sha256:a1b2c3d4e5f6...
```

## Units

| Measurement | Unit | Notes |
|-------------|------|-------|
| Position | meters | 3D coordinates [x, y, z] |
| Orientation | quaternion | [x, y, z, w] |
| Time | seconds | Decimal precision to milliseconds |
| Force | newtons | Contact forces |
| Velocity | m/s | Linear velocity |
| Angular Velocity | rad/s | Rotation speed |

## Versioning

All formats use **semantic versioning**: `MAJOR.MINOR.PATCH`

- MAJOR: Breaking changes
- MINOR: Backward-compatible additions
- PATCH: Bug fixes

## Contact

For technical questions about API formats:
jonathan@jonathanarvay.com
