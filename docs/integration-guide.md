# AXIS-Scalpel Integration Guide

This guide explains how to integrate with the AXIS-Scalpel platform for medical device training applications.

## Overview

Integration follows a four-phase workflow:

1. **Authoring**: Create training scenarios
2. **Submission**: Package and submit to AXIS-Scalpel runtime
3. **Execution**: Training runs with evidence generation
4. **Validation**: Retrieve and verify evidence artifacts

## Prerequisites

- AXIS-Scalpel commercial license
- Access credentials (API key or runtime installation)
- Training content authoring tools (Unity adapter recommended)

## Phase 1: Scenario Authoring

### 1.1 Define Training Scenario

Create a scenario JSON file following the schema:

```json
{
  "scenario_id": "your_scenario_name",
  "version": "1.0.0",
  "metadata": {
    "title": "Your Training Scenario",
    "author": "Your Organization",
    "created_at": "2026-01-14T00:00:00Z"
  },
  "environment": {
    "world_ref": "path/to/world.world",
    "physics_model": "rigid_v1"
  },
  "training_objectives": [
    {
      "objective_id": "objective_1",
      "type": "completion",
      "criteria": { /* ... */ }
    }
  ]
}
```

See [schemas/scenario.schema.json](../schemas/scenario.schema.json) for complete specification.

### 1.2 Create World Geometry

Define 3D environment using supported formats:
- Unity prefabs → exported via AXIS Unity adapter
- GLTF/GLB models
- Custom `.world` format

### 1.3 Define PCE Safety Policy

Create safety boundaries:

```json
{
  "pce_policy_id": "your_policy",
  "spatial_constraints": {
    "work_envelope": { /* boundaries */ }
  },
  "temporal_constraints": {
    "max_velocity": { /* limits */ }
  },
  "force_constraints": {
    "max_contact_force_newtons": 10.0
  }
}
```

### 1.4 Package as AXP

Use AXIS packaging tool (requires license):

```bash
axis-cli pack create \
  --scenario scenario.json \
  --world world.world \
  --pce-policy policy.json \
  --output training_scenario.axp
```

## Phase 2: Submission to Runtime

### Option A: Offline Facility Mode

For air-gapped regulatory environments:

```bash
# Copy AXP to facility
cp training_scenario.axp /axis-facility/packs/

# Verify signature
axis-cli facility verify-pack training_scenario.axp

# Approve for execution
axis-cli facility approve training_scenario.axp
```

### Option B: Enterprise Server Mode

For networked deployments:

```bash
# Submit to server
axis-cli submit \
  --api-key YOUR_API_KEY \
  --axp training_scenario.axp \
  --endpoint https://axis-server.your-org.com
```

### Option C: Desktop Player Mode

For development and testing:

```bash
# Run directly
axis-cli run training_scenario.axp
```

## Phase 3: Execution & Evidence Generation

### 3.1 Runtime Execution

AXIS-Scalpel automatically:
- Validates scenario integrity
- Enforces PCE safety boundaries
- Generates event ledger (NDJSON)
- Logs refusals
- Creates replay proof with hashes

### 3.2 Evidence Artifacts Generated

```
evidence/
├── ledger.ndjson          # Event log (all state changes)
├── refusals.ndjson        # Safety refusal log
├── replay_proof.json      # Determinism verification
├── report.json            # Session summary
├── evidence_manifest.json # Artifact inventory
└── evidence.sig           # Cryptographic signature
```

### 3.3 Real-Time Monitoring (Enterprise)

```python
# Python client example (requires license)
from axis_client import AxisClient

client = AxisClient(api_key='YOUR_KEY')
session = client.get_session('session_id')

# Stream events
for event in session.stream_events():
    print(f"Frame {event.frame}: {event.type}")
    
# Check refusals
refusals = session.get_refusals()
if refusals:
    print(f"Warning: {len(refusals)} safety boundaries triggered")
```

## Phase 4: Evidence Validation

### 4.1 Retrieve Evidence Bundle

```bash
# Download evidence
axis-cli evidence download \
  --session-id sess_20260114_120000 \
  --output ./evidence_bundle/
```

### 4.2 Verify Cryptographic Signature

```bash
# Verify integrity
axis-cli evidence verify \
  --bundle ./evidence_bundle/ \
  --public-key axis_public.key
```

### 4.3 Validate Determinism

```bash
# Replay and verify hashes match
axis-cli replay verify \
  --evidence ./evidence_bundle/ \
  --expect-hash sha256:abc123...
```

### 4.4 Parse Evidence for Regulatory Submission

```python
import json

# Load evidence
with open('evidence_bundle/report.json') as f:
    report = json.load(f)

# Extract key metrics
session_duration = report['execution_summary']['simulation_time_seconds']
refusal_count = report['refusal_log']['refusal_count']
determinism_verified = report['execution_summary']['replay_verified']

# Generate regulatory report
regulatory_data = {
    'training_session_id': report['session_metadata']['session_id'],
    'scenario_version': report['session_metadata']['scenario_ref']['version'],
    'operator_certification': report['session_metadata']['operator']['certification_level'],
    'safety_compliance': refusal_count == 0,
    'execution_determinism': determinism_verified,
    'evidence_signature_valid': True  # from verification step
}
```

## Integration Patterns

### Pattern 1: Unity Editor Workflow

```
Unity Scene
    ↓ (AXIS Unity Adapter)
AXP Package
    ↓ (Submit to AXIS-Scalpel)
Training Execution
    ↓ (Evidence Generation)
Regulatory Evidence Bundle
```

### Pattern 2: Automated CI/CD

```yaml
# GitHub Actions example
- name: Package Scenario
  run: axis-cli pack create --scenario scenario.json

- name: Run Validation
  run: axis-cli run scenario.axp --validate-only

- name: Submit to QA Environment
  run: axis-cli submit --endpoint $QA_SERVER
```

### Pattern 3: Offline Regulatory Submission

```
Development → Package → Transfer (USB) → Facility → Execute → Archive Evidence
```

## Troubleshooting

### Scenario Validation Errors

**Error**: "Schema validation failed: missing required field 'pce_policy_ref'"

**Solution**: Ensure all required fields are present. Use JSON schema validator:

```bash
axis-cli validate scenario.json
```

### Refusal During Execution

**Error**: "R7: Silent optimization detected"

**Solution**: Review refusal log to identify cause. Common issues:
- Non-deterministic algorithms
- Missing audit trail
- Unapproved approximations

### Evidence Verification Failed

**Error**: "Signature verification failed"

**Solution**: Ensure you're using correct public key. Evidence must be verified with key that matches private key used for signing.

## API Reference

See [api-reference.md](api-reference.md) for complete file format specifications.

## Compliance & Regulatory

See [compliance-overview.md](compliance-overview.md) for medical device regulatory framework.

## Support

**Commercial License Holders:**
- Email: jonathan@jonathanarvay.com
- Documentation: https://docs.axis-scalpel.com (requires login)

**Pre-Sales Questions:**
- Email: jonathan@jonathanarvay.com
- Demo Request: Schedule via website
