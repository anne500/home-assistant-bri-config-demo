# 🔐 Security workflow review | December 11, 2026

🟢 Cleanup verified in configuration CI.

- [Historical checkpoint](https://github.com/anne500/home-assistant-bri-config-demo/tree/ee4d813441753a3f100f0f7922e07840844fc99a) and [green configuration run](https://github.com/anne500/home-assistant-bri-config-demo/actions/runs/48838529420) are preserved.
- Active demo2-ci installs pytest, PyYAML and yamllint on Python 3.10; it does not directly install Home Assistant or orjson.
- Removed the unused inherited bri-multi-agent workflow from imports. It targeted master and contained an unpinned Home Assistant fallback. Its original bytes remain in Git history. Active YAML validation and all five configuration tests are unchanged.
- Master and sort_manifests branch trees were inspected: neither contains the inherited BRI workflow; both contain hassfest, whose upstream action is outside this configuration-only assessment.
- [Official advisory](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/).
- Acceptance: active CI passes YAML lint and all five tests at cleanup commit. This does not establish Home Assistant runtime security.

## 🟢 Verified configuration-only acceptance

[Run 48843369783, job 150189045251](https://github.com/anne500/home-assistant-bri-config-demo/actions/runs/48843369783/job/150189045251): YAML lint passed; 5 passed in 0.04 s. Python 3.10.22; install log lists pytest 9.2.0, PyYAML 6.0.4, yamllint 1.38.0 and no Home Assistant/orjson packages. This is not runtime security certification.

## 🎨 Security workflow and regression evidence

![Security architecture and regression graph](../assets/security-verification-20261211.svg)

The five original configuration checks passed both before and after the cleanup. No runtime dependency upgrade is needed for the active configuration-only workflow.
