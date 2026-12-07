<div align="center">

# Eksse DDOS

### Authorized Network Resilience & Load-Testing Toolkit

**A project maintained by Shamir Bhuiyan**

[shamirbhuiyan4@gmail.com](mailto:shamirbhuiyan4@gmail.com)

---

**Use only in an isolated lab or against systems you own and are explicitly authorized to test.**

Never use this software to disrupt, overload, bypass protections on, or gain unauthorized access to any service.

</div>

---

## About

Eksse DDOS is a Python-based network testing project with a command-line interface and an optional local web panel. It is intended for controlled learning, defensive validation, and resilience testing where the operator has written authorization and a defined test window.

This is a maintainer-branded distribution of an existing open-source network-testing codebase. The rebranding applies to this project's presentation and does not claim authorship of pre-existing code. All original source notices and license terms remain in effect; see [LICENSE](LICENSE).

## Project goals

- Keep testing within systems and environments that you control.
- Help operators understand service behavior in a deliberately limited, monitored test.
- Encourage a written scope, explicit rate and duration limits, an emergency stop plan, and coordination with the hosting provider.
- Never target third-party services, shared infrastructure, or public IP ranges without explicit authorization.

## Safety first

This software contains traffic-generation capabilities that can cause service disruption and may be unlawful when misused. **Do not treat a public website as a test target.** Before any authorized exercise:

1. Get written permission from the system owner and hosting/network providers.
2. Use an isolated test environment where possible; otherwise document the exact in-scope host and test window.
3. Define conservative limits and monitor service health, bandwidth, and provider alerts throughout.
4. Have an operator ready to stop the exercise immediately if any unexpected impact occurs.
5. Do not use evasion, amplification, reflection, or third-party proxy infrastructure.

The maintainer does not authorize or support unlawful or disruptive use. You are responsible for following applicable laws, provider terms, and the permission granted by the system owner.

## Repository contents

- `start.py` — Python command-line application and local utility console.
- `config.json` — application configuration.
- `files/` — supporting text data used by the application.
- `web/` — optional local web control panel.
- `Dockerfile` and `docker-compose.yml` — container build configuration.

## Requirements

- Python 3.11 or newer
- Dependencies listed in [`requirements.txt`](requirements.txt)
- For the optional web panel, see [`web/requirements.txt`](web/requirements.txt) and [`web/package.json`](web/package.json)

## Installation

Clone this repository and install the Python dependencies:

```bash
git clone https://github.com/eksses/DDOS.git
cd DDOS
python3 -m pip install -r requirements.txt
```

If your repository URL differs, use the clone URL shown by your Git hosting page. Use a virtual environment where practical:

```bash
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python3 -m pip install -r requirements.txt
```

## Local utilities

The application includes a utility console for local diagnostics and status checks. Open it with:

```bash
python3 start.py tools
```

The console also provides commands for help and installation diagnostics. Use `HELP` to see the commands available in your checkout and `DOCTOR` to check the local setup. Utility checks should be limited to systems you own or are authorized to inspect.

## Optional web panel

Install the web panel dependencies using the platform helper:

```bash
# Linux / macOS
bash web/scripts/install.sh

# Windows
web\scripts\install.bat
```

Start the panel from the project CLI:

```bash
python3 start.py WEB
```

By default, the panel is intended for local use at `http://127.0.0.1:5000`. Keep it bound to a trusted local environment; do not expose the panel publicly without appropriate authentication and network controls.

## Docker

Build the included container from the repository root:

```bash
docker compose build
```

Review `docker-compose.yml` and the Dockerfile before running containers. Containerization does not make unauthorized testing safe or permitted. Keep any exercise confined to an authorized, isolated environment.

## Configuration and responsible testing

Review `config.json` before using the application. Do not run traffic-generation functions against any external target.

For defensive planning, the network layer determines what you observe—not a license to generate disruptive traffic:

- **Layer 3/4 (network/transport):** in an explicitly approved lab, assess routing, firewall rules, connection handling, packet loss, and network capacity through monitoring and a bounded test plan.
- **Layer 7 (application):** in staging, assess response latency, error rates, saturation points, and dependency health with a purpose-built load-testing tool and conservative limits.

Start with monitoring and a written test plan. Use only isolated services you control, with explicit authorization, a defined test window, owner-approved ceilings, and an immediate stop procedure. Do not use amplification, reflection, evasion, or third-party infrastructure. Stop if service health degrades. The dashboard repeats this scope guidance; it intentionally does not provide attack recipes.

## Support and contributions

For project questions or corrections, contact **Shamir Bhuiyan** at [shamirbhuiyan4@gmail.com](mailto:shamirbhuiyan4@gmail.com). When reporting an issue, include the operating system, Python version, relevant error output, and steps to reproduce. Do not include secrets, tokens, private addresses, or personal data in public reports.

Contributions should preserve upstream copyright and license notices and must not add features intended to facilitate attacks, evasion, amplification, or unauthorized targeting.

## License and attribution

See [LICENSE](LICENSE) for the license governing this repository. This rebrand does not replace, remove, or transfer the original project's copyright or licensing terms. Eksse DDOS is maintained by Shamir Bhuiyan; the source code includes work from its original authors and contributors.

---

<div align="center">

**Eksse DDOS · Maintained by Shamir Bhuiyan**

[Contact the maintainer](mailto:shamirbhuiyan4@gmail.com)

</div>
