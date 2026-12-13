# Syntakt · Machine 45

**Independent research on Syntakt OS 1.41**　 /　 [Technical handoff](MACHINE45_TECHNICAL_HANDOFF.md) · [Evidence](EVIDENCE_INDEX.md) · [DSP header](include/machine45_dsp_api.h)

Can Syntakt give a new Machine its own identity while preserving every stock Machine? This study follows public ID 45 through the menu, parameter transport and Sound storage. Reusing an existing renderer for the first experiment separates that identity question from the design of a new synthesis engine.

> **Research only · Do not flash.** This repository contains documentation, a source-level DSP interface and a read-only metadata checker. No firmware image, deployable patch or proprietary code is included. Hardware behavior is unverified.

![IDs 0 through 44 belong to stock Machines. The proposed 46th Machine occupies ID 45. Its source interface has eight raw 16-bit controls.](docs/identity.svg)

## Choose a starting point

| Question | Reference |
| --- | --- |
| How would the new identity survive selection and storage? | [Architecture and open questions](MACHINE45_TECHNICAL_HANDOFF.md) |
| Which claims have supporting records? | [Evidence index](EVIDENCE_INDEX.md) · [Source catalog](docs/SOURCE_CATALOG.md) |
| What can a DSP author use independently? | [Source contract](docs/DSP_ABI.md) · [C header](include/machine45_dsp_api.h) |
| What was checked in the private audit? | [Validation summary](metadata/VALIDATION_SUMMARY.json) · [Frozen baseline](docs/FROZEN_BASELINE.md) |
| What is excluded from publication? | [Publication policy](docs/PUBLICATION_POLICY.md) · [Review](PUBLICATION_REVIEW.md) |
| What could go to upstream maintainers? | [Unsubmitted discussion draft](GITHUB_ISSUE_DRAFT.md) |

## Reading the evidence

The [audit summary](metadata/VALIDATION_SUMMARY.json) reports zero mismatches in **4,096** bounded arithmetic comparisons and **312** helper cases. Both ran on the host. Whole-device emulation and hardware testing remain open. The catalog identifies private source material by name and hash. The public files alone cannot reproduce the frozen candidate.

| Area | Qualification |
| --- | --- |
| Distinct MAIN raw ID 45 and recorded menu/metadata edits | Confirmed locally by static analysis |
| Public ID 45 → compact selector 45 → implementation family e12 | Strongly supported by static evidence. Peer timing and coherency remain unobserved. |
| Eight native parameter fields and local DSP consumers | Local consumers confirmed by static analysis. Full transport has strong indirect support. |
| Sound-v7 current-Kit Machine-byte save/load | Confirmed by static analysis on the recovered accepted-record route |
| Standalone Sound application and Pattern Machine restoration | Unproven |
| Enter/leave 45, Sound-lock precedence, complete p-lock lifecycle | Not verified end-to-end |
| Arbitrary native DSP installation | Blocked / unproven |
| Device acceptance, audibility and runtime performance | Untested / unproven |

## Inspect the source interface

The portable [header](include/machine45_dsp_api.h) declares eight raw 16-bit controls in knob order, up to 72 bytes of borrowed state and a signed 32-bit local output sample. A host compiler can check the declarations without any firmware files.

```sh
printf '#include "machine45_dsp_api.h"\n' | cc -std=c11 -Iinclude -x c -fsyntax-only -
python3 tools/check_stock_metadata.py --help
```

## Check stock metadata

Python standard library only. Supply your own legitimately extracted **stock 1.41**
sections; no images are included here:

```sh
python3 tools/check_stock_metadata.py --main path/to/main.bin --section7 path/to/section7.bin
```

The tool checks exact input hashes and selected metadata. It does not validate the
private candidate or a complete Machine lifecycle, and it does not write firmware
or access hardware. No dependencies or global setup are required.

## Community context

The handoff is intended to complement [SyntHack OS](https://github.com/Angelo-politek/Synthack-OS)
and [SY FM4](https://github.com/Rxuting/sy-fm4), not duplicate their frameworks.
FM4 extends existing Machine 4; this research concerns separate public identity 45.
Resource allocation, shared CPU 2 loading and version ports should be coordinated
with their maintainers. See the pinned source versions in
[UPSTREAM_SOURCES.json](metadata/UPSTREAM_SOURCES.json).

The first integration experiment should register the independent identity with
borrowed metadata and an existing renderer, then test selection, transitions and
persistence in the community emulator framework. Custom DSP installation can be
qualified separately. See the handoff's recommended implementation sequence.

## License and exclusions

MIT applies to the independently authored documentation, API and tool included
here. It grants no rights in Elektron firmware, code, assets or trademarks.
This project is not affiliated with or endorsed by Elektron or the cited projects.
Do not add firmware images, original opcode/disassembly dumps, captured coefficient
tables, binary diffs or deployable packages. See [LICENSE](LICENSE).
