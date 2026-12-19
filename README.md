<div align="center">

### 0xVyper

<sub><i>He who fights with monsters should see to it that he does not become a monster himself.</i></sub>

<br>

`vulnerability research` · `offensive security` · `coordinated disclosure`

<br>

[![duality.zip](https://img.shields.io/badge/duality.zip-portfolio-8b0000?style=flat-square&labelColor=0d0d0d)](https://duality.zip)
[![HackerOne](https://img.shields.io/badge/hackerone-0xvyper-8b0000?style=flat-square&logo=hackerone&logoColor=white&labelColor=0d0d0d)](https://hackerone.com/0xvyper)
[![CVE](https://img.shields.io/badge/CVE-2021--48030-8b0000?style=flat-square&labelColor=0d0d0d)](https://www.vulncheck.com/advisories/http-server-spa-1.0.0-through-1.3.0-unauthenticated-path-traversal-via-server-js)

</div>

<br>

```
$ whoami
breaking things to understand them, then writing down how to catch it.
```

#### disclosures

| id | target | class | |
|---|---|---|---|
| **CVE-2021-48030** | `http-server-spa` (npm) | path traversal · CWE-22 | [advisory](https://www.vulncheck.com/advisories/http-server-spa-1.0.0-through-1.3.0-unauthenticated-path-traversal-via-server-js) · [poc](https://github.com/0xVyper/CVE-2021-48030-PoC) |
| CVE-2026-151070 | `php` mysqlnd | SQLi escaping bypass · n-day PoC | [poc](https://github.com/0xVyper/CVE-2026-151070-PoC) |
| — | 15 reports | code generators, frameworks, libraries, infra | under embargo |

#### tooling

- [**Mihra**](https://github.com/0xVyper/Mihra) — zero-trust command channel + read-only Linux hiding audit (LD_PRELOAD, hidden PIDs, eBPF/ftrace rootkits)

#### stack

<img src="https://skillicons.dev/icons?i=go,python,c,ts,linux,docker,bash&theme=dark&perline=7" height="32">

<br>

<sub>writeups and papers at <a href="https://duality.zip">duality.zip</a> · nothing unpatched is published before the vendor's fix</sub>
