# 🏡 Home Assistant BRI Config Demo #2

![Project overview and reading map](assets/readme-overview.svg)

**🟦 Learn engineering · 🟩 Portfolio evidence · 🟪 PhD research**

Validate Home Assistant configuration through YAML linting and five automated checks.

[![CI](https://github.com/anne500/home-assistant-bri-config-demo/actions/workflows/demo2-ci.yml/badge.svg)](https://github.com/anne500/home-assistant-bri-config-demo/actions/workflows/demo2-ci.yml)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![Home%20Assistant](https://img.shields.io/badge/Home%20Assistant-Examples-18BCF2?logo=homeassistant&logoColor=white)
![Scope](https://img.shields.io/badge/Scope-Configuration%20baseline-7C3AED)
[![Verified](https://img.shields.io/badge/Verified-5%2F5%20tests-15803D)](https://github.com/anne500/home-assistant-bri-config-demo/actions/runs/48837079373)

## 🧭 Explore the project

[🟦 Foundation](#foundation) · [🧩 Contributions](#contributions) · [🗺️ Roadmap](#roadmap) · [🏗️ Architecture](#architecture) · [🚀 Setup](#setup) · [🧪 Results & verification](#verification) · [🔐 Security verification](#security) · [🗂️ Evidence & guides](#evidence) · [🟪 Thesis connection](#research) · [🎨 Visual standard](VISUAL_STYLE.md)

<a id="foundation"></a>

## 🟦 Foundation and provenance

This doctoral research demonstration builds on inherited Home Assistant custom-configuration examples. It is separate from the Darsh Shah/freeCodeCamp learning series. Original example documentation and the inherited [license](LICENSE) are retained below.

<a id="contributions"></a>

## 🧩 Baseline and contributions

| Origin | Item | Scope or contribution | Verification |
|---|---|---|---|
| 🟦 Inherited foundation | Home Assistant examples | Custom component and configuration examples | [Original documentation](#attribution) |
| 🧩 Implemented adaptation | Configuration baseline | YAML files and lint configuration | [Config](config/) |
| 🧩 Implemented extension | Five automated checks | Directory, required file, YAML presence, parseability, no tabs | [Tests](tests/test_yaml_config.py) |
| 🧩 Implemented extension | Dedicated CI workflow | YAML lint and pytest | [Workflow](.github/workflows/demo2-ci.yml) |
| 🟡 Planned extension | Runtime validation | Home Assistant execution and evidence interface | [Roadmap](#roadmap) |

<a id="roadmap"></a>

## 🗺️ Research roadmap

![Implemented baseline and proposed roadmap](assets/research-roadmap.svg)

<a id="architecture"></a>

## 🏗️ Workflow architecture

![Implemented workflow architecture](assets/architecture.svg)

The dedicated CI job checks out the repository, installs Python dependencies, runs yamllint and executes five pytest checks. It does not start a Home Assistant instance.

<a id="setup"></a>

## 🚀 Setup and reproduction

Use Python 3.10 as configured in the CI workflow. In an isolated environment:

```bash
python -m pip install pytest pyyaml yamllint
python -m yamllint .
python -m pytest -q
```

These are local baseline checks. The [CI workflow](.github/workflows/demo2-ci.yml) defines the hosted execution. No hardware or LLM API key is needed for this scope.

<a id="verification"></a>

## 🧪 Results and verification

**Historical functional baseline (before advisory remediation):**

![Verified CI counts and measurements](assets/verification-results.svg)

🟢 [Fresh CI passed on December 11, 2026](https://github.com/anne500/home-assistant-bri-config-demo/actions/runs/48837079373) at [7b1235f](https://github.com/anne500/home-assistant-bri-config-demo/commit/7b1235f12e686c576a702407ebb82ef09ba594c3).

| Metric | Observed |
|---|---:|
| YAML lint | Pass |
| Configuration tests | 5/5 passed |
| Pytest duration | 0.04 s |
| CI job | Success |

The five checks cover configuration directory, configuration.yaml, YAML file presence, YAML parsing, and tab characters.

[Full verification record and CI evidence](docs/VERIFICATION_20261211.md)

<a id="security"></a>

## 🔐 Security remediation and verification | December 11, 2026

![Advisory-specific architecture and before/after test graph](assets/security-verification-20261211.svg)

🟢 **YAML lint and 5/5 configuration tests passed after inherited workflow cleanup.** [Verified implementation commit](https://github.com/anne500/home-assistant-bri-config-demo/commit/47b867e04e7c9a4bdcab4530f8ff2bdabeeeb271) · [CI evidence](https://github.com/anne500/home-assistant-bri-config-demo/actions/runs/48843369783)

| Check | Before | After |
|---|---|---|
| YAML lint | Pass | Pass |
| Configuration tests | 5/5 | 5/5 |
| Unused inherited BRI workflow | Present | Removed from imports |
| Active workflow HA/orjson install | None | None |

The original inherited workflow remains available in Git history; no active configuration tests were changed.

[🔐 Full security verification record](docs/SECURITY_VERIFICATION_20261211.md) · [Official advisory](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) · [Comparative research matrix](https://github.com/anne500/release-truth/blob/main/docs/verification/BRI_COMPARATIVE_EVIDENCE_20261211.md)

Scope: configuration-only validation, not Home Assistant runtime security certification.

<a id="evidence"></a>

## 🗂️ Evidence and guides

| Artifact | Purpose |
|---|---|
| [Verification record](docs/VERIFICATION_20261211.md) | Historical functional CI results and limits |
| [Security verification](docs/SECURITY_VERIFICATION_20261211.md) | Advisory response, fresh CI, dependency evidence and boundaries |
| [CI workflow](.github/workflows/demo2-ci.yml) | Reproducible job definitions |
| [Configuration](config/) | YAML inputs |
| [Test implementation](tests/test_yaml_config.py) | Five configuration tests |
| [Visual standard](VISUAL_STYLE.md) | Consistent reading map and architecture palette |
| [Comparative research evidence](https://github.com/anne500/release-truth/blob/main/docs/verification/BRI_COMPARATIVE_EVIDENCE_20261211.md) | Cross-case research analysis |

## ⚠️ Limitations and next steps

These checks do not establish Home Assistant runtime functionality, device behavior or full integration compatibility. Live model analysis and runtime validation remain future work.

<a id="research"></a>

## 🟪 Thesis connection

IDS901-3 doctoral research investigates generative AI (GenAI) for Build, Release and Integration (BRI) engineering. This demonstration isolates configuration integration and validation. [ReleaseTruth](https://github.com/anne500/release-truth) separately studies release decision quality, source evidence and safeguards. A shared evidence interface is proposed, not implemented. No productivity or production-safety improvement is claimed.

<a id="attribution"></a>

## 📚 Attribution and original documentation

The inherited Home Assistant examples remain subject to their original license. The doctoral BRI workflow, validation and documentation are distinct project contributions.

<details>
<summary>Read inherited Home Assistant example documentation</summary>

### Examples of Home Assistant custom config

Home Assistant can be extended in many different ways. This repository contains a collection of examples how to customize Home Assistant. This repository is organized like your config directory, copying any file to your config directory in the same path as it is in this repo will allow you to use it. Refer to the header of each example for further instructions how to get started.

 - **Custom components:** these are components that Home Assistant can load by being referenced from `configuration.yaml` just like built-in components.
 - **Panels:** these are custom panels that can be included in the frontend using [the `panel_custom` component][panel-custom].

[panel-custom]: https://home-assistant.io/components/panel_custom/

</details>
