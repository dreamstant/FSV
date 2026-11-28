# FSV（FR Studio Voicebank/F Singer）
F Singer

An Open Voicebank Format & Standard for Singing Voice Synthesis

F Singer is an independent, open voicebank format designed for singing voice synthesis.

It provides a standardized way to organize, record, configure, and distribute singing voicebanks. F Singer is originally designed for FR Studio, but its format is intended to be independent of any particular editor or synthesis engine.

About

F Singer aims to establish an open and extensible voicebank ecosystem.

Its native voicebank format is called FSV (FR Singer Voicebank).

Unlike formats that depend on existing singing synthesis software, FSV has its own file structure, phoneme system, recording specifications, and voicebank configuration.

FSV Format

Property| Specification
Format Name| FSV
Full Name| FR Singer Voicebank
Current Version| 1.0 (Draft)
File Extension| ".fsv"
Container| ZIP-based Archive
Audio Format| WAV
Audio Encoding| PCM
Synthesis Method| Sample-Based Synthesis
UTAU Dependency| None

Features

- Multi-Pitch Support — Multiple recorded pitch samples within one voicebank.
- Multi-Voice Support — Multiple voice styles within one voicebank.
- Multiple Recording Modes — CV, VCV, CVVC, and future extensions.
- Independent Phoneme System — A dedicated phoneme and alias management system.
- Flexible Configuration — Configurable sample timing and synthesis parameters.
- Archive Distribution — Voicebanks distributed as ".fsv" archives.
- Extensibility — Designed to support future format extensions.

Specifications

The F Singer standard is divided into several technical specifications.

Document| Description
"FSV-1.0.md"| Core FSV format specification
"phonemes.md"| Phoneme and alias specifications
"recording.md"| Voice recording specifications
"audio.md"| Audio file requirements
"synthesis.md"| Sample-based synthesis specifications

Repository Structure

F-Singer/
├── README.md
├── LICENSE
├── SPECIFICATION.md
├── CHANGELOG.md
│
├── specifications/
│   ├── FSV-1.0.md
│   ├── phonemes.md
│   ├── recording.md
│   ├── audio.md
│   └── synthesis.md
│
├── schemas/
│   ├── manifest.schema.json
│   ├── voice.schema.json
│   └── phonemes.schema.json
│
└── examples/
    ├── manifest.json
    └── phonemes.json

Relationship with FR Studio

F Singer was originally designed for FR Studio, an open-source singing voice editor and synthesis engine.

However, FSV is intended to remain an independent format.

Third-party developers may implement FSV support in their own applications, provided that they follow the published specifications.

F Singer defines the voicebank format. FR Studio provides one implementation of it.

Project Status

F Singer is currently in the specification and development stage.

Component| Status
FSV Architecture| Draft
FSV 1.0 Specification| Draft
Multi-Pitch System| Designed
Multi-Voice System| Designed
Recording Standards| Planned
Phoneme Standards| Planned
JSON Schemas| Planned
Reference Implementation| Planned

Specifications may change before the first stable release.

Contributing

Contributions, suggestions, and discussions about the F Singer format are welcome.

Developers and voicebank creators are encouraged to participate in improving the specifications.

License

The licensing terms for the FSV specification and related materials will be documented separately.

---

F Singer — A Voice of Its Own.
