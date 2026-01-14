# AXIS-Scalpel Architecture Overview

## System Design Philosophy

AXIS-Scalpel is built on three core principles:

1. **Deterministic Execution**: All training runs are reproducible with hash verification
2. **Evidence-First**: Every operation generates audit artifacts for regulatory compliance
3. **Refusal-Driven Safety**: The system explicitly refuses unsafe operations rather than silently failing

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     AXIS-Scalpel Platform                    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │   Scenario   │───▶│   Runtime    │───▶│   Evidence   │  │
│  │   Ingestion  │    │    Kernel    │    │  Generation  │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
│         │                    │                    │          │
│         ▼                    ▼                    ▼          │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │  Validation  │    │   Refusal    │    │   Signing    │  │
│  │   Framework  │    │  Enforcement │    │  & Crypto    │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Scenario Ingestion
- Loads training scenarios from AXP (AXIS Pack) files
- Validates schema compliance
- Checks physics model consistency
- Verifies PCE policy completeness

### 2. Runtime Kernel
- Executes deterministic simulation
- Enforces fixed time-step execution
- Maintains provenance chain
- Generates event ledger

### 3. Refusal Enforcement
Automatically enforces 12 refusal conditions:
- **R7**: Silent optimization without audit trail
- **R9**: Artifact modification without version increment
- **R10**: Artifact deletion without deprecation
- **R11**: Hidden configuration parameters
- **R12**: Silent approximation in deterministic calculations

### 4. Evidence Generation
Produces regulatory-grade artifacts:
- Event ledger (NDJSON format)
- Refusal log
- Replay proof with hash verification
- Session report with metadata

### 5. PCE (Perceptual Constraint Engine)
Defines safety boundaries:
- Spatial constraints (work envelope)
- Temporal constraints (motion limits)
- Authority constraints (permission model)
- Fidelity constraints (rendering accuracy)

## Authority Model

```
┌──────────────────────────────────────────────────────────┐
│                   Authority Classes                       │
├──────────────────────────────────────────────────────────┤
│  HUMAN_PRIMARY      │ Surgeon/Operator Decisions         │
│  HUMAN_SECONDARY    │ Instructor/Admin Oversight         │
│  SYSTEM_KERNEL      │ Safety Enforcement (refusals)      │
│  SYSTEM_SHELL       │ UI/Presentation Layer              │
│  OEM_AUTHORITY      │ Hardware Manufacturer Constraints  │
│  REGULATORY_AUTHORITY│ FDA/Medical Device Requirements   │
└──────────────────────────────────────────────────────────┘
```

**Key Invariant**: Human authority cannot override system refusals. The system enforces safety boundaries that were established during configuration.

## Time Domains

1. **T_PRE_OP**: Planning and configuration (before training)
2. **T_INTRA_OP**: Active training execution
3. **T_POST_OP**: Review and analysis (after training)
4. **T_OFFLINE**: Regulatory review and audit

Different authority allocations apply in each domain.

## Data Flow

```
Input Scenario (AXP)
    │
    ▼
Schema Validation
    │
    ▼
PCE Policy Check
    │
    ▼
Runtime Execution ──┬──▶ Event Ledger
    │               │
    │               ├──▶ Refusal Log
    │               │
    │               └──▶ Replay Proof
    │
    ▼
Evidence Signing
    │
    ▼
Signed Evidence Bundle
```

## Determinism Guarantees

- **Fixed Time-Step**: 60 Hz simulation clock (16.67ms per frame)
- **Deterministic Math**: IEEE 754 compliance with explicit rounding
- **Hash Verification**: SHA-256 of execution state at checkpoints
- **Replay Validation**: Multi-iteration replay with hash comparison

## File Formats

| Format | Purpose | Schema |
|--------|---------|--------|
| `.axp` | Training scenario package | [schemas/axp-manifest.schema.json](../schemas/axp-manifest.schema.json) |
| `ledger.ndjson` | Event log | [schemas/ledger.schema.json](../schemas/ledger.schema.json) |
| `replay_proof.json` | Determinism proof | [schemas/replay-proof.schema.json](../schemas/replay-proof.schema.json) |
| `report.json` | Session summary | [schemas/report.schema.json](../schemas/report.schema.json) |

## Integration Points

1. **Scenario Authoring**: Create AXP files with Unity/Unreal adapters
2. **Runtime Execution**: Submit to AXIS-Scalpel kernel (requires license)
3. **Evidence Retrieval**: Parse evidence artifacts for regulatory submission
4. **Replay Verification**: Validate determinism with independent replay

## Next Steps

- Review [Integration Guide](integration-guide.md) for implementation details
- Explore [API Reference](api-reference.md) for file format specifications
- See [Compliance Overview](compliance-overview.md) for regulatory framework
