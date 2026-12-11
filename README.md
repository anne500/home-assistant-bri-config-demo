## 🟣 Doctoral BRI research demonstration #2

**Scope:** Home Assistant configuration structure and YAML (YAML Ain't Markup Language) validation.

```mermaid
flowchart LR
 A[Configuration files] --> B[YAML lint]
 B --> C[Five pytest checks]
 C --> D[CI status]
 classDef purple fill:#ede9fe,stroke:#7c3aed,color:#2e1065
 classDef green fill:#dcfce7,stroke:#16a34a,color:#052e16
 class A,B,C purple
 class D green
```

| Check | Evidence |
|---|---|
| Configuration directory | Present |
| configuration.yaml | Required |
| YAML files | Required |
| YAML parsing | PyYAML safe_load |
| Tab characters | Rejected |

[Five implemented tests](tests/test_yaml_config.py) · [CI workflow](.github/workflows/demo2-ci.yml) · [CI runs](https://github.com/anne500/home-assistant-bri-config-demo/actions)

### ▶ Reproduce

```bash
python -m pip install pytest pyyaml yamllint
python -m yamllint .
python -m pytest -q
```

This is a syntax/structure baseline, not validation of Home Assistant runtime behavior, physical devices or a live GenAI agent. Historical successful execution was previously reported; new verification is tracked separately.

[Comparative research evidence](https://github.com/anne500/release-truth/blob/main/docs/verification/BRI_COMPARATIVE_EVIDENCE_20261211.md)

---

# Examples of Home Assistant custom config

Home Assistant can be extended in many different ways. This repository contains a collection of examples how to customize Home Assistant. This repository is organized like your config directory, copying any file to your config directory in the same path as it is in this repo will allow you to use it. Refer to the header of each example for further instructions how to get started.

 - **Custom components:** these are components that Home Assistant can load by being referenced from `configuration.yaml` just like built-in components.
 - **Panels:** these are custom panels that can be included in the frontend using [the `panel_custom` component][panel-custom].

[panel-custom]: https://home-assistant.io/components/panel_custom/
