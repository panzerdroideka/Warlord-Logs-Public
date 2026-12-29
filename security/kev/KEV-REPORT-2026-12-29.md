# CISA KEV — 2026.12.28
- Miljø: `Ubuntu 26.04.1 LTS`
- Kjerne: `6.18.34-tkg--wils-v2.0`
- Totalt i KEV: 1870

## Nøkkelpakker installert (live sjekk mot KEV + APT)

- `falkon`: `4:25.12.3-0ubuntu1` | APT: oppdatert (`4:25.12.3-0ubuntu1`) | Status: OK (ingen direkte treff i KEV)
- `kdeconnect`: `25.12.3-0ubuntu1` | APT: oppdatert (`25.12.3-0ubuntu1`) | Status: OK (ingen direkte treff i KEV)
- `openssh-server`: `1:10.2p1-2ubuntu3.8` | APT: oppdatert (`1:10.2p1-2ubuntu3.8`) | Status: **AVKLART (Not affected)** (2026-12-29) | Ref: `hxxps://ubuntu[.]com/security/CVE-2026-123158`
  - Notes: Ubuntu 26.04 LTS resolute bruker glibc og PAM (ikke musl libc uten PAM); openssh-ssh1 er ikke installert. (Dato sjekket: 2026-12-29)
- `openssl`: `3.5.5-1ubuntu3.8` | APT: oppdatert (`3.5.5-1ubuntu3.8`) | Historisk KEV-treff: `CVE-2014-0160` (gammel sårbarhet, f.eks. Heartbleed — ikke antatt aktiv i Ubuntu 26.04.1 LTS) | Ref: `hxxps://ubuntu[.]com/security/CVE-2014-0160`
- `curl`: `8.18.0-1ubuntu2.9` | APT: oppdatert (`8.18.0-1ubuntu2.9`) | Status: OK (ingen direkte treff i KEV)
- `systemd`: `259.9-0ubuntu0.1` | APT: oppdatert (`259.9-0ubuntu0.1`) | Status: OK (ingen direkte treff i KEV)
- `mesa-vulkan-drivers`: `26.2.4-1ubuntu1~26.04.1` | APT: oppdatert (`26.2.4-1ubuntu1~26.04.1`) | Status: OK (ingen direkte treff i KEV)

## Siste 10 i KEV (ikke oppdaget installert i dette OS, men aktive sårbarheter!)

- `CVE-2026-152654` (2026-12-28) — SonicWall / SMA1000 Appliances | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-152654`
- `CVE-2026-139968` (2026-12-28) — Six Apart / Movable Type | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-139968`
- `CVE-2026-155261` (2026-12-28) — Rocket Software / Rocket Terminal Emulator | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-155261`
- `CVE-2026-156442` (2026-12-23) — Quantum / CatDV | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-156442`
- `CVE-2026-156441` (2026-12-23) — Quantum / CatDV | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-156441`
- `CVE-2026-125615` (2026-12-23) — Six Apart / Movable Type | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-125615`
- `CVE-2026-144980` (2026-12-23) — Six Apart / Movable Type | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-144980`
- `CVE-2026-138442` (2026-12-22) — ServiceNow / ServiceNow AI Platform | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-138442`
- `CVE-2026-145459` (2026-12-22) — Apple / iOS and iPadOS | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-145459`
- `CVE-2026-152070` (2026-12-18) — Acronis / Acronis Backup | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-152070`
