#  AXIS-Scalpel Demo & Integration Guide

** EVALUATION LICENSE ONLY - FORKING PROHIBITED**

> **NOTICE:** This repository is provided for evaluation and reference purposes only.
> Forking, derivative works, and commercial use without license are strictly prohibited.
> See [LICENSE](LICENSE) for complete terms.
>
> **Full implementation available under commercial license:** jonathan@jonathanarvay.com

---

**Public Documentation & Integration Resources**

This repository provides documentation, examples, and integration guides for **AXIS-Scalpel**, a medical device training platform for surgical robotics. The full proprietary implementation is available under commercial license.

---

##  What is AXIS-Scalpel?

AXIS-Scalpel is a deterministic training platform designed for medical robotics applications with:

- **Regulatory Compliance**: Built-in Gate 9 medical device certification framework
- **Deterministic Execution**: Reproducible training runs with hash verification
- **Evidence Generation**: Automatic audit trails for regulatory submissions
- **Refusal System**: 12 enumerated safety boundaries preventing unsafe operations
- **Authority Framework**: Clear responsibility allocation across human/system boundaries

##  Documentation

- **[Architecture Overview](docs/architecture.md)** - System design and component interaction
- **[Integration Guide](docs/integration-guide.md)** - How to integrate with AXIS-Scalpel
- **[API Reference](docs/api-reference.md)** - File formats and interfaces
- **[Compliance Overview](docs/compliance-overview.md)** - Regulatory framework approach

##  Repository Contents

```
axis-scalpel-demo/
 docs/              # Architecture and integration documentation
 examples/          # Sample scenarios and configurations
 schemas/           # JSON schemas for file formats
 LICENSE            # Evaluation License (READ THIS FIRST)
```

##  Example Files

### Sample Scenario Configuration
See [examples/sample-scenario.json](examples/sample-scenario.json) for a complete training scenario definition.

### Evidence Artifact Format
See [examples/evidence-artifact-example.json](examples/evidence-artifact-example.json) for audit trail structure.

### PCE Policy Example
See [examples/pce-policy-example.json](examples/pce-policy-example.json) for Perceptual Constraint Engine safety boundaries.

##  Commercial Licensing

The full AXIS-Scalpel implementation with proprietary algorithms, validation framework, and test suites is available under commercial license:

** Full Implementation Repository (Private):**
https://github.com/lastmanupinc-hub/AXIS-Scalpel

**License Types:**
- Single Deployment License
- Enterprise Multi-Site License
- OEM Integration License
- Custom Regulatory Collaboration

**Contact:** jonathan@jonathanarvay.com

##  Key Features (Full Implementation)

-  **186 passing tests** across 3 validation phases
-  **Determinism validation** with multi-iteration verification
-  **Artifact versioning** with full provenance tracking
-  **Refusal enforcement** automating 12 safety conditions
-  **Evidence signing** with cryptographic verification
-  **Gate 9 certification** framework with medical device crossmap
-  **Governance documents** (Authority Binding, Capability Envelope)

##  Getting Started

1. **Read License**: Review [LICENSE](LICENSE) for permitted use
2. **Review Documentation**: Start with [docs/architecture.md](docs/architecture.md)
3. **Explore Examples**: Check [examples/](examples/) for sample files
4. **Understand Schemas**: Review [schemas/](schemas/) for data formats
5. **Contact for License**: Reach out to jonathan@jonathanarvay.com for commercial access

##  Integration Workflow

1. Define training scenarios using scenario schema
2. Configure PCE policies for safety boundaries
3. Submit to AXIS-Scalpel runtime (requires license)
4. Receive evidence artifacts for regulatory submission
5. Validate determinism with replay verification

See [docs/integration-guide.md](docs/integration-guide.md) for detailed steps.

##  Legal & Intellectual Property

**This Demo Repository**: Evaluation License Only
-  Viewing and evaluation permitted
-  Forking prohibited
-  Derivative works prohibited
-  Commercial use without license prohibited

**Full Implementation**: Proprietary License
Copyright (c) 2026 Last Man Up Inc. All Rights Reserved.

**Trademarks**: "AXIS-Scalpel" is a trademark of Last Man Up Inc.

**Trade Secrets**: Core algorithms and implementation details are proprietary trade secrets.

##  Anti-Forking Protection

** WARNING:** This repository uses a restrictive evaluation license.

Prohibited activities include:
- Creating forks or clones for development
- Implementing competing products based on these materials
- Using schemas/examples in production without license
- Reverse engineering the proprietary implementation

Violations will result in legal action for copyright infringement, trademark infringement, and trade secret misappropriation.

##  Contact

**Commercial Licensing:** jonathan@jonathanarvay.com
**Technical Questions:** jonathan@jonathanarvay.com

---

*AXIS-Scalpel is designed for medical device training applications and is subject to regulatory requirements. Organizations must conduct their own safety validation and obtain appropriate regulatory clearances.*
