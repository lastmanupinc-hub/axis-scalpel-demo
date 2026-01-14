# Medical Device Compliance Overview

AXIS-Scalpel is designed to generate evidence artifacts that support **FDA regulatory submission** under the medical device framework.

## Regulatory Framework

### Device Classification

AXIS-Scalpel training content is designed to support:

- **Class I/II Medical Devices**: Training simulators for surgical instruments
- **510(k) Premarket Notification**: Substantial equivalence submissions
- **De Novo Classification**: Novel training device pathways
- **PMA (Premarket Approval)**: High-risk device training programs

### Applicable Standards

| Standard | Title | Relevance |
|----------|-------|-----------|
| **IEC 62304** | Medical Device Software Lifecycle | Software development process |
| **ISO 13485** | Quality Management Systems | Manufacturing quality |
| **ISO 14971** | Risk Management | Hazard analysis and control |
| **ASTM F2792** | Additive Manufacturing | Phantom/model fabrication |
| **ASTM F2154** | Surgical Training | Simulation-based training |

## Evidence-Driven Compliance

### Core Principles

AXIS-Scalpel generates **provable, auditable evidence** for every training session:

1. **Deterministic Replay**: Bit-for-bit reproducible simulations
2. **Cryptographic Signatures**: Tamper-evident evidence bundles
3. **Refusal Logging**: Complete safety boundary violations
4. **Audit Trail**: Every event tracked in event ledger

### Evidence Artifacts

| Artifact | Purpose | Regulatory Use |
|----------|---------|----------------|
| **Event Ledger** | Timestamped action log | Demonstrate training occurred |
| **Refusal Log** | Safety violations | Show guardrails worked |
| **Replay Proof** | Determinism verification | Prove evidence authenticity |
| **Evidence Bundle** | Complete session data | Submit to regulatory body |

## Risk Management Integration

### ISO 14971 Alignment

AXIS-Scalpel supports risk management through:

1. **Hazard Identification**: PCE policies encode known hazards
2. **Risk Control Measures**: Refusal conditions = control measures
3. **Residual Risk Evaluation**: Refusal logs show control effectiveness
4. **Post-Market Surveillance**: Evidence trends show real-world risks

### PCE Policy as Risk Control

Physical & Cognitive Excellence (PCE) policies map directly to ISO 14971:

```
Risk: Excessive force on tissue
→ Hazard: Tissue damage
→ Control Measure: max_contact_force_newtons = 5.0
→ Evidence: Refusal R12 logs when force > 5.0N
```

## Design History File (DHF)

Evidence artifacts contribute to **DHF** requirements:

### Design Input

- **Training Objectives**: Scenario JSON defines intended use
- **Safety Requirements**: PCE policies specify safety boundaries

### Design Output

- **Training Content**: AXP package contains complete scenario
- **Evidence Format**: Structured outputs match requirements

### Design Verification

- **Deterministic Replay**: Proves implementation correctness
- **Refusal Testing**: Demonstrates safety boundaries work

### Design Validation

- **Training Effectiveness**: Objective achievement metrics
- **Clinical Correlation**: Evidence links to real-world performance

## Quality Management System (QMS)

### Document Control

All AXIS-Scalpel artifacts are **versioned** and **checksummed**:

- Scenario version: `1.0.0` (semantic versioning)
- Content hash: `sha256:a1b2c3d4...` (tamper detection)
- Signature: Ed25519 (authenticity)

### Traceability

Event ledger provides **complete traceability**:

```
Training Objective → Scenario → Execution → Evidence → Regulatory Submission
```

### Change Control

Version bumps enforce **change control**:

- Refusal R9: Unauthorized modification (version unchanged)
- Refusal R10: Unauthorized deletion (no deprecation marker)

## Clinical Validation Support

Evidence artifacts support **clinical validation studies**:

### Study Design

1. **Define Objectives**: Training objectives = study endpoints
2. **Execute Training**: Capture evidence for all participants
3. **Analyze Results**: Parse evidence bundles for metrics
4. **Statistical Analysis**: Aggregate objective achievement rates

### Metrics Available

From evidence artifacts:

- **Completion Rate**: Did trainee finish scenario?
- **Objective Achievement**: Which objectives passed/failed?
- **Safety Violations**: How many refusals occurred?
- **Time to Proficiency**: Session duration trends
- **Error Patterns**: Refusal code distribution

## Post-Market Surveillance

Aggregate evidence supports **post-market monitoring**:

### Trending Analysis

- **Refusal Code Distribution**: Are certain violations common?
- **Objective Failure Patterns**: Which tasks are hardest?
- **Training Duration**: Is curriculum effective?

### Adverse Event Reporting

If training system contributes to adverse event:

1. Retrieve evidence bundle for session
2. Verify determinism with replay proof
3. Analyze refusal log for safety boundary violations
4. Submit evidence to FDA via MAUDE

## 510(k) Submission Guidance

### Substantial Equivalence Demonstration

Use AXIS-Scalpel evidence to show training effectiveness:

**Predicate Device**: Traditional cadaver training
**Your Device**: AXIS-Scalpel training simulator

| Aspect | Predicate | Your Device | Evidence |
|--------|-----------|-------------|----------|
| Training Outcomes | Surgical proficiency | Surgical proficiency | Objective achievement logs |
| Safety | Supervisor oversight | Automated guardrails | Refusal logs (0 violations) |
| Validation | Subjective assessment | Objective metrics | Evidence bundle analysis |

### Performance Testing

Evidence supports **performance testing** requirements:

1. **Human Factors**: Trainee completion rates from evidence
2. **Software Validation**: Deterministic replay proves correctness
3. **Risk Analysis**: Refusal logs demonstrate risk controls

## Documentation Checklist

For regulatory submission, provide:

- [ ] **Training Content Description**: Scenario JSON + documentation
- [ ] **Safety Specifications**: PCE policy with risk justification
- [ ] **Evidence Format Specification**: API reference documentation
- [ ] **Validation Study Report**: Clinical trial using evidence bundles
- [ ] **Sample Evidence**: Representative evidence bundles
- [ ] **Determinism Proof**: Replay proof showing reproducibility
- [ ] **Signature Verification**: Public key + verification process
- [ ] **Risk Management File**: ISO 14971 with PCE policy mapping

## Common Regulatory Questions

### Q: How do you ensure evidence isn't tampered with?

**A:** Cryptographic signatures (Ed25519) + content hashes (SHA-256) + deterministic replay proofs.

### Q: Can you prove the simulation is accurate?

**A:** Deterministic replay allows validation studies: same inputs → same outputs, every time.

### Q: How do you demonstrate safety?

**A:** Refusal logs show safety boundaries prevented violations. Zero R12 refusals = no silent approximations.

### Q: What if a trainee's evidence is questioned?

**A:** Replay the session from the event ledger. Determinism guarantees identical results.

## Limitations

**Important:** AXIS-Scalpel provides evidence generation tools, not regulatory approval.

- ✅ Generates compliant evidence artifacts
- ✅ Implements risk control measures (PCE policies)
- ✅ Provides audit trails and determinism
- ❌ Does NOT guarantee FDA clearance
- ❌ Does NOT replace clinical validation studies
- ❌ Does NOT substitute for regulatory consulting

## Getting Started with Compliance

1. **Define Training Objectives**: Map to clinical competencies
2. **Specify Safety Boundaries**: Create PCE policies from risk analysis
3. **Run Validation Study**: Collect evidence bundles from trainees
4. **Analyze Evidence**: Parse for objective achievement, refusals
5. **Prepare Submission**: Package evidence + documentation

## Contact

For regulatory strategy consultation:
jonathan@jonathanarvay.com

**Note:** This overview is informational only. Consult with regulatory professionals for your specific submission.
