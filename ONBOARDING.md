# SoCratics — Team Onboarding & Status

**Project:** SoCratics — Open-source reprogrammable protocol emulator ASIC
**Challenge:** Jane Street Protocol Emulator Challenge (deadline: 2027-01-18)
**Repo:** https://github.com/nirnayrana/SoCratics
**Fabrication:** Tiny Tapeout, IHP 130nm CMOS5L, 8x4 tiles (~1.0 mm²)

---

## 1. What SoCratics is

A tiny **reprogrammable processor** whose instruction set is built around
reading pins, writing pins, and cycle-exact waits. The protocol lives in
**firmware**, not in silicon — the same die can be reprogrammed after
fabrication to speak UART, SPI, I2C, and future protocols.

This is the core requirement of the challenge: a chip with fixed UART/SPI/I2C
hardware blocks "misses the point". Verification methodology (formal, constrained
random, AI-assisted) is a major judging criterion.

---

## 2. Current status

### Done
- Repo created at `nirnayrana/SoCratics`, based on the Tiny Tapeout IHP Verilog
  template (`ttihp27a` tooling).
- `info.yaml` filled and validated:
  - `title: "SoCratics"`, `top_module: "tt_um_socratics"`, `tiles: "8x4"`,
    `clock_hz: 50000000`.
  - All 24 pins of the pinout documented (draft labels — edit as needed).
- `docs/info.md` has real "How it works", "How to test", "External hardware"
  content (no placeholders).
- Top module renamed: `src/tt_um_socratics.v`, module `tt_um_socratics`.
- `test/tb.v` and `test/Makefile` updated to the new module/file name.
- CI `docs` job passing locally (reproduced with `yq` and `tt_tool.py`).

### Not started yet
- **Architecture / ISA design** — the biggest open decision. Needs a one-page
  ISA spec before any RTL.
- **RTL implementation** — `src/tt_um_socratics.v` is still the template example.
- **Toolchain** — assembler, disassembler, instruction-set simulator, program
  loader.
- **Protocol firmware** — UART first, then SPI, then I2C.
- **Verification** — cocotb tests, formal properties, mutation testing.


---

## 3. One-time environment setup (every team member)

### 3.1 Clone the repo

    git clone git@github.com:nirnayrana/SoCratics.git ~/Jane_street_Pro_Emu/tt-emulator
    cd ~/Jane_street_Pro_Emu/tt-emulator

SSH key required (see 3.2). For HTTPS, use a Personal Access Token — GitHub does
not accept account passwords for Git operations.

### 3.2 SSH key for GitHub (skip if already configured)

    ssh-keygen -t ed25519 -C "your_email@example.com"
    eval "$(ssh-agent -s)"
    ssh-add ~/.ssh/id_ed25519
    cat ~/.ssh/id_ed25519.pub

Paste the public key at https://github.com/settings/ssh/new, then verify:

    ssh -T git@github.com

### 3.3 Python environment + Tiny Tapeout tools

    mkdir -p ~/ttsetup
    cd ~/ttsetup
    [ -d tt-support-tools ] || git clone https://github.com/TinyTapeout/tt-support-tools.git
    python3 -m venv ~/ttsetup/venv
    source ~/ttsetup/venv/bin/activate
    pip install -r ~/ttsetup/tt-support-tools/requirements.txt

### 3.4 yq (mikefarah/go build — the one CI uses)

    if ! command -v yq >/dev/null || ! yq --version 2>&1 | grep -q mikefarah; then
      sudo wget -qO /usr/local/bin/yq \
        https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
      sudo chmod +x /usr/local/bin/yq
    fi
    yq --version

### 3.5 Simulation + hardening tools (needed for RTL phase)

    sudo apt update
    sudo apt install -y iverilog verilator gtkwave
    source ~/ttsetup/venv/bin/activate
    pip install cocotb pytest

Docker is required for local LibreLane hardening — follow
https://docs.docker.com/engine/install/ubuntu/, then:

    sudo usermod -aG docker $USER
    newgrp docker

IHP PDK environment variables (add to ~/.bashrc):

    export PDK_ROOT=~/ttsetup/pdk
    export PDK=ihp-sg13cmos5l
    export LIBRELANE_TAG=3.0.0rc1
    pip install librelane==$LIBRELANE_TAG

---

## 4. Pre-push checklist (run before every git push)

    cd ~/Jane_street_Pro_Emu/tt-emulator
    source ~/ttsetup/venv/bin/activate
    yq -r '.project.source_files[]' info.yaml
    python ~/ttsetup/tt-support-tools/tt_tool.py \
      --project-dir ~/Jane_street_Pro_Emu/tt-emulator \
      --check-docs --pdk ihp-sg13cmos5l
    git status

Expected output of step 2: "Documentation check passed successfully." with no
"Couldn't find verilog module" error.

---

## 5. Hard rules / gotchas

- info.yaml YAML strictness: # must be preceded by whitespace or be at the
  start of a line. A comment glued to a value is rejected by yq (go-yaml),
  which aborts the CI docs job. PyYAML locally will silently accept it —
  always validate with yq.
- Pinout is top-level in info.yaml, not nested under project:. All 24 pins
  (ui[0..7], uo[0..7], uio[0..7]) must be present; missing keys are hard errors.
- docs/info.md must not contain the literal strings "Explain how your project
  works" or "Explain how to use your project".
- Top module must be tt_um_socratics and the file tt_um_socratics.v must match
  source_files in info.yaml.
- Do not commit .bak files or scratch files. Use .gitignore.
- The template remote points at the official Tiny Tapeout template. Do not
  push to it. To pull template updates: git fetch template then
  git merge template/main.

---

## 6. How to move forward — next steps in order

1. Write the ISA spec (docs/isa.md, one page). Decide instruction encoding,
   register set or accumulator model, pin operations (IN, OUT, SET, CLR,
   TOGGLE), timing primitive (WAIT n vs timestamp-as-operand), program-loading
   interface. Freeze before writing RTL.
2. Implement the core in src/tt_um_socratics.v (or split into helper modules
   and list them in info.yaml source_files).
3. Build the toolchain in tools/: assembler, disassembler, cycle-accurate
   simulator, host loader.
4. Write cocotb tests in test/test.py: unit tests, ISS-vs-RTL co-simulation,
   protocol tests against independent software models.
5. Protocol firmware in firmware/: UART TX/RX first, then SPI, then I2C.
6. Verification hardening: formal properties (SymbiYosys), mutation testing,
   gate-level SDF simulation.
7. Local hardening: ./tt/tt_tool.py --create-user-config then
   ./tt/tt_tool.py --ihp --harden.

---

## 7. Useful links

- Tiny Tapeout IHP template: https://github.com/TinyTapeout/ttihp-verilog-template
- Tiny Tapeout support tools: https://github.com/TinyTapeout/tt-support-tools
- Tiny Tapeout local hardening guide: https://tinytapeout.com/hdl/installing-tools/
- Challenge contact: asic-competition@janestreet.com

---

## 8. Team

| Name | GitHub | Role / focus |
|---|---|---|
| Nirnay Rana | @nirnayrana | Repo owner, bootstrap, architecture lead |
| _(add members here)_ | | |

