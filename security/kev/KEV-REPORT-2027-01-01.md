# CISA KEV — 2026.12.31
- Miljø: `Ubuntu 26.04.1 LTS`
- Kjerne: `6.18.34-tkg--wils-v2.0`
- Totalt i KEV: 1883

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

- `CVE-2026-160777` (2026-12-31) — Halo Service Solutions / HaloPSA | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-160777`
- `CVE-2026-107105` (2026-12-30) — Trellix / Trellix HX Console | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-107105`
- `CVE-2026-149566` (2026-12-30) — Broadcom / VMware vCenter | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-149566`
- `CVE-2026-13403` (2026-12-30) — Trellix / Trellix HX Console | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-13403`
- `CVE-2026-107101` (2026-12-30) — Trellix / Trellix HX Console | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-107101`
- `CVE-2026-94182` (2026-12-30) — PaperCut / PaperCut NG/MF | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-94182`
- `CVE-2026-160616` (2026-12-30) — PaperCut / PaperCut NG/MF | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-160616`
- `CVE-2026-160618` (2026-12-30) — PaperCut / NG/MF | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-160618`
- `CVE-2026-160619` (2026-12-30) — PaperCut / MF | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-160619`
- `CVE-2026-161211` (2026-12-29) — Validator / Nu.Validator | Ref: `nvd[.]nist[.]gov/vuln/detail/CVE-2026-161211`
