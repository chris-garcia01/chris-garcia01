## Hey, I'm Christian

MS in Computer Science from UTEP with a Graduate Certificate in Cyber Security.
Currently studying for CompTIA Security+ (SY0-701).

I build software with security treated as a design requirement. Most of what's
here sits somewhere between the two.

---

### Projects

**SpecTuner** — AI agent that analyzes Unity games and generates mods to run them
on lower-spec hardware. I built the code-analysis side in C#/.NET: assembly
inspection, a cached index of decompiled assemblies so the model reads targeted
excerpts instead of whole files, and a Roslyn safety layer that compiles
AI-written mods against each game's own assemblies and rejects any that touch
processes, the network, the filesystem, the registry, or native code.

**Keyhash Vault** — Password manager and TOTP authenticator for iOS and Android
in Flutter/Dart. Argon2id wraps a 256-bit vault key, XChaCha20-Poly1305
(libsodium) seals all data, and Have I Been Pwned checks run over k-anonymity so
only a 5-character SHA-1 prefix leaves the device. TOTP implemented to RFC 6238.
249 unit and widget tests plus iOS simulator integration tests. Biometric unlock
was removed after device testing showed the secure-storage plugin could release
protected keys without a fresh fingerprint.

**ZKPASP**: Zero-knowledge proof protocol that prevents ARP spoofing by having a device prove it owns its IP/MAC binding without revealing its credentials. Adapted a peer-reviewed IEEE SaTML 2025 codebase in Python using the Poseidon hash. Validated against 19 test cases, including spoofed credentials, address mismatches, and replay attacks, with every case handled correctly.

**SHPE/MAES UTEP Chapter App** — Led the UI redesign of the joint chapter app in
React for iOS and Android: shared theme, navigation, and core screens.

---

### Tech

**Languages** — Python, C#, C, Java, JavaScript, TypeScript, Dart, SQL, HTML/CSS

**Security** — Nmap, Wireshark, Metasploit, Netcat, Hydra, John the Ripper,
applied cryptography, zero-knowledge proofs, threat modeling, vulnerability
assessment, static analysis

**Frameworks & Libraries** — React, Node.js, Svelte, Flutter, Tailwind CSS,
.NET, Roslyn, libsodium

**Tools** — Git, Docker, Neo4j, Linux

---

### Also

**INFILTR8** — Reconnaissance analysis platform sponsored by U.S. Army DEVCOM,
built over two semesters. Quality Manager/V&V on a nine-person team; built the
analysis page backend. Svelte, TypeScript, Python, Neo4j. Private repository.

---

Open to security engineering, application security, and software engineering
roles. Available now.
