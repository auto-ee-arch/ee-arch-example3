# ee-arch-example3

Official **Arction** reference **Architecture Project** modeling a realistic **Central Compute + Front/Rear Zonal** automotive E/E architecture across **ADAS**, **Cockpit**, **Body**, and **Powertrain** domains.

## Reviewing the architecture

The central and zonal controllers use the hardware kind `ecu`. Their names and wiring describe their roles. This example uses `schema_version: 2` and project ID `ee-arch-example3`. Use the Arction 2.7.0 CLI and viewer together.

In the Explorer, expand **Interfaces** and select `de-motor-torque` under `if-torque-telemetry`. The [powertrain PDU](communication/powertrain.yaml) places torque at bit 0 and temperature at bit 16. The [body PDU](communication/body.yaml) includes a two-bit tailgate command. The [camera PDU](communication/adas.yaml) carries an opaque variable-length video payload.

In Desktop, select `pdu-rear-access` and choose **Bit Layout…**. Bytes 22–23 are reserved for E2E and bytes 24–31 for SecOC. Select **Tailgate Command** and click byte 22, bit 0 to preview a protection conflict. Choose **Cancel** and **Discard Changes** to leave the example unchanged.

In **Communication Topology**, select **Automotive Ethernet 10G Backbone** in the Networks bar or `net-eth-backbone` in the Explorer. Under **Protocol & Timing Constraints**, follow VLAN 10 and queue 6 to `if-front-camera-stream`. Its 20 ms maximum latency is a declared requirement. The bandwidth budget accounts for 450 Mbps of peak camera traffic on each traversed link. Both CAN-FD buses declare 500 kbps arbitration and 5000 kbps data rates, with explicit 5 Mbps budgets.

### Following the tailgate request through the gateway

Open **Communication Matrix → CAN/CAN-FD** and choose **Rear Zone CAN-FD Bus**. Select [Frame 0x108](communication/can-fd.yaml) to inspect the 10-bit target travel request. The rear ZCU sends it to the rear body module. Switch to **LIN** and select [Frame 16](communication/latch.yaml). The module now publishes the same `pdu-latch-request` to the smart latch. The Network changes the Frame’s Owner from Platform to Body.

The [Tailgate LIN bus](physical/networks/latch.yaml) runs at 19.2 kbit/s. Each 20 ms cycle includes a 10 ms command slot and a 10 ms feedback slot. Two 64-bit transmissions per cycle consume 6.4 kbit/s, or **33.3%** of the bus. Select the **Latch Control Loop** `ScheduleTable` to see the slot order. In a disposable Desktop copy, shorten the first slot to 4 ms and save to see `lin_slot_too_short`.

The front radar publishes one 64-byte Frame every 4 ms (250 Hz). The CAN-FD budgets include nominal arbitration, the faster data phase, CRC and conservative stuffing. Front and rear utilization are **76.3%** and **54.2%** respectively.

### Inspecting Ethernet SocketConnections

The Ethernet backbone in [backbone.yaml](physical/networks/backbone.yaml) declares CIDR subnets for its VLANs (`10.10.0.0/24` ADAS, `10.20.0.0/24` Cockpit, `10.30.0.0/24` Diagnostics). Open **Communication Matrix → Socket (UDP/TCP)** to inspect [sockets.yaml](communication/sockets.yaml):

- **Front Camera Video UDP** (`sock-camera-video`) packs the continuous variable-length `pdu-camera-video` stream from `node-front-camera` (`10.10.0.30:dynamic`) to `node-ccu` (`10.10.0.10:5000`) on VLAN 10 / PCP 6 without double-counting its 320/450 Mbps profile.
- **Front / Rear Zonal Telemetry UDP** (`sock-front-zonal-telemetry`, `sock-rear-zonal-telemetry`) pack gatewayed radar, inverter, and BMS PDUs into multi-PDU UDP sockets from `node-zcu-front` (`10.10.0.20`) and `node-zcu-rear` (`10.10.0.21`) to `node-ccu`.
- **Motion & Power Control TCP** (`sock-motion-control-tcp`) carries `pdu-motion-request` and `pdu-power-limit` over a `server · persistent` TCP connection from `node-ccu:30500` to `node-zcu-front:dynamic`.

### Inspecting SOME/IP and DDS ServiceBindings

Both cross-Node **Service** Interfaces on `net-eth-backbone` are bound in [services.yaml](communication/services.yaml), clearing the `partially_packed` warning on the Ethernet backbone without double-counting their bandwidth:

- **Communication Matrix → SOME/IP**: **Composited Cockpit Display SOME/IP** (`sb-display-video-someip`, owned by Cockpit via `fn-cluster-hmi`) binds `if-display-video` on VLAN 20 (`10.20.0.10:30510` → `10.20.0.40:dynamic`) with Service/Instance `0x1001 / 0x0001` (`v1.0`), SOME/IP-SD (`224.244.224.245:30490`), method `SetDisplayLayout`, event `CompositedFrameStream`, field `BacklightLevel`, and multicast eventgroup `DisplayVideoEvents` (`239.20.0.1:30511`) whose member bandwidths sum to `280 / 420 Mbps`.
- **Communication Matrix → DDS**: **Vehicle Body & Comfort State DDS** (`sb-vehicle-body-state-dds`, owned by Body via `fn-front-zone-io`) binds `if-vehicle-body-state` on VLAN 10 (`10.10.0.20:7400` → `node-ccu` and `node-zcu-rear`, sharing each Node’s VLAN 10 IP with `sockets.yaml`) in DDS Domain `0` with topics `Vehicle/DoorAndLockState` and `Vehicle/LightingAndWiperState` demonstrating RxO-compatible multi-consumer DataReader QoS and topic bandwidth sums matching `2.5 / 5.0 Mbps`.

### Inspecting Vehicle Diagnostics (DoIP, CAN-TP, UDS)

Vehicle diagnostics are modeled as per-Node `diagnostics{}` blocks plus an ordinary `ecu` **Tester** (`node-diag-tester` in [diagnostics.yaml](physical/nodes/diagnostics.yaml), wired to Central Ethernet Switch port `p5` via `link-diag-tester-backbone`). Open **Communication Matrix → Diagnostics** to inspect:

- **DoIP Gateway, Edges, and Ethernet Targets**: `node-diag-tester` (`tester`, `0x0E00`), `node-ccu` (`gateway`, `0x0100`), `node-zcu-front` (`edge`, `0x0200`), `node-zcu-rear` (`edge`, `0x0201`), `node-ivi-display` (`node`, `0x0300`), and `node-front-camera` (`node`, `0x0310`).
- **CAN-TP Targets & Derived UDS CAN Rows**: Front CAN-FD targets (`node-front-radar` `0x710/0x718`, `node-inverter-ecu` `0x720/0x728`, `node-front-lighting` `0x730/0x738`) translated via `node-zcu-front` (`edge`), and Rear CAN-FD targets (`node-rear-radar` `0x740/0x748`, `node-bms-ecu` `0x750/0x758`, `node-rear-body-module` `0x760/0x768`) translated via `node-zcu-rear` (`edge`)—all sharing functional broadcast `0x7DF` and collision-free against authored Frames `0x100..0x108`, with zero impact on network bandwidth Budgets.
- **Explicit `DiagnosticRoute`**: [`droute-inverter-ecu`](allocations/diagnostics.yaml) pins the path from `node-diag-tester` to `node-inverter-ecu` and inherits Owner `team-powertrain` from `node-inverter-ecu`’s Domain.
- **Diagnostic Paths Overlay & Reprogramming Budget**: Toggle **Diagnostic Paths** on **Communication Topology** (Desktop or Pages) to highlight `node-diag-tester`, the `gateway`/`edge` translation nodes (`node-ccu`, `node-zcu-front`, `node-zcu-rear`), and target paths with click-to-trace focus. Under **Budget → Reprogramming Budget** (configured with `efficiency: 0.5`, `warning_pct: 80%`, `error_pct: 100%` in [arction.yaml](arction.yaml)), six DoIP and CAN-TP targets are sized against their nominal path bottleneck (`link-diag-tester-backbone` @ `100 Mbps` for Ethernet targets and `net-canfd-front` / `net-canfd-rear` @ `5 Mbps` for CAN-FD targets)—including `node-ccu` (`6.40 / 10.00 min`, `64.0%`, `ok`), `node-ivi-display` (`1.60 / 5.00 min`, `32.0%`, `ok`), `node-zcu-front` / `node-zcu-rear` (`0.26 / 2.00 min`, `12.8%`, `ok`), `node-bms-ecu` (`0.64 / 1.50 min`, `42.7%`, `ok`), and `node-inverter-ecu` (`1.28 / 1.50 min`, `85.3%`, intentional near-threshold `warning`) with zero leakage into driving-state network bandwidth Budgets.

### Following the camera TSN Stream

In **Communication Topology**, enable **TSN**. The Central Ethernet Switch is the grandmaster of gPTP domain 1. Its host port and the CCU uplink use a 1 ms Qbv cycle and reserve 20% for queue 3 via Qav. The inter-zone ring link (`link-zcu-ring`) uses `gptp_role: master` on the Front ZCU switch and `gptp_role: passive` on the Rear ZCU switch to keep the domain 1 clock tree loop-free.

The [front-camera stream](logical/adas.yaml) uses traffic class 6. The [Front ZCU's integrated switch](physical/nodes/zones.yaml) (`node-zcu-front-switch`) replicates each frame onto its direct 2.5G uplink to the Central Ethernet Switch and a backup ring path through the Rear ZCU's integrated switch (`node-zcu-rear-switch`). The Central Ethernet Switch (`node-eth-switch`) eliminates duplicates and forwards a single stream to the CCU, keeping high-bandwidth camera video off both ZCU MCU host uplinks and protecting against any single backbone link failure.

```text
                                    ┌────────── Front Backbone (2.5G) ──────────┐
Front Camera → Front ZCU Switch ────┤                                           ├→ Central Ethernet Switch → CCU
                  Replicate         └── Ring (1G) → Rear ZCU Switch → Rear BB ──┘         Eliminate
```

The [camera InterfaceRoute](allocations/adas.yaml) protects the ring segment from `node-zcu-front-switch` to `node-eth-switch`. The solid primary path and dashed backup path each carry 320 Mbps on average and 450 Mbps at peak. The orange shared Links outside that segment (`link-front-camera-zcu` and `link-ccu-backbone`) carry one copy.

Open `route-front-camera-stream` in Desktop to inspect **IEEE 802.1CB**. The configured differential delay limit is 2000 µs. The primary path's queue-6 Qbv cycle is 500 µs (`node-zcu-front-switch.p1`), while the backup ring path traverses 1000 µs (`node-zcu-front-switch.p3`) plus 500 µs (`node-zcu-rear-switch.p1`), giving a 1000 µs difference in Arction's static estimate. The media stream supplies bandwidth only, so the 64-entry Vector history and 100 ms reset timeout are example settings. Actual device sizing requires frame timing. Set the limit to 999 µs to reproduce `frer_differential_delay_exceeded`, then restore 2000 µs.

### Inspecting VLAN membership

The canvas shows the integrated switches inside the CCU and both Zone Controllers, along with seven physical backbone Links (including the internal host uplinks and the inter-zone ring backup link). The Ethernet Network groups these Links and holds the VLAN catalog. Selecting it highlights the devices and ports on the backbone. The dedicated camera Link and shared CAN-FD buses stay visible but dimmed.

The Central Ethernet Switch ports p0 through p3 in [central-compute.yaml](physical/nodes/central-compute.yaml) and the backbone/ring ports on both ZCU switches in [zones.yaml](physical/nodes/zones.yaml) declare `ethernet.vlan_network: net-eth-backbone`. All seven backbone Links in [backbone.yaml](physical/networks/backbone.yaml) inherit that Network through their bound switch ports. The CCU, ZCU, and ring Links use explicit VLAN allowlists. The display Link relies on its access ports. The dedicated camera Link has no catalog on either endpoint and remains independent.

In Desktop, select `link-zcu-front-backbone`. The **Network** selector shows **(inherit: net-eth-backbone)**. Its bound switch ports supply the catalog for both ends of this Link. Configuring a different Network on either endpoint would trigger a conflict. The unwired p4 can still have a VLAN without adding a Link.

Use the **VLAN** selector to check the switch wiring.

- **10 · ADAS** highlights p0, p1 and p2 on the Central Ethernet Switch, the host/backbone/ring ports on both ZCU switches, and all six VLAN 10 Links interconnecting the CCU and both zonal controllers.
- **20 · Cockpit** highlights p0 and p3 and both Links between the CCU, switch and display.
- **30 · Diagnostics** highlights p0 and the unwired p4. Choose **Focus** to see just the CCU uplink. Choose **Back to Overview** to restore the full diagram.

To inspect the configuration in Desktop, select `node-eth-switch` and open **Manage Ports…**.

| Switch port | Destination | Untagged (PVID) | Tagged | Link allows |
|---|---|---|---|---|
| p0 | CCU | 10 ADAS | 20 Cockpit, 30 Diagnostics | 10, 20, 30 |
| p1 | Front ZCU Switch (`node-zcu-front-switch`) | 10 ADAS | — | 10 |
| p2 | Rear ZCU Switch (`node-zcu-rear-switch`) | 10 ADAS | — | 10 |
| p3 | Cockpit display | 20 Cockpit | — | No extra restriction |
| p4 | Reserved gateway expansion | 30 Diagnostics | — | Unwired |
| p5 | Diagnostic Tester (`node-diag-tester`) | — | — | 100BASE-TX DoIP service link |

To assign a VLAN to the remaining unconfigured port p5, choose the backbone in **VLAN Network** and select an existing PVID. Queue 6 remains a separate priority constraint for the camera stream.

### Following a VLAN across the switch

Select [`if-display-video`](logical/cockpit.yaml) in the Explorer. **Protocol & Timing Constraints** shows **Inferred VLAN 20**. The Interface omits `vlan_id`. The CCU and switch p0 carry VLAN 20 tagged, while switch p3 and display eth0 carry it untagged. Only VLAN 20 works on both Links. The inferred route carries 420 Mbps peak on each Link.

For a negative test in a disposable copy, set `allowed_vlans: [10]` on the display Link. Run `arction-cli check .` to see `vlan_unreachable`. Restore the Link and change only p3 from PVID 20 to tagged VLAN 20 to reproduce `vlan_tag_mismatch` against display eth0.

## Architecture Highlights

- **Central Compute + Zonal Topology**:
  - `node-ccu` (`ecu`) partitioned into three isolated **ComputePartitions**: `part-adas-soc` (ADAS SoC & NPU), `part-cockpit-soc` (Digital Cockpit IVI SoC), and `part-safety-mcu` (ASIL-D Safety MCU Island).
  - `node-zcu-front` and `node-zcu-rear` (`ecu`) each hosting an integrated TSN Ethernet switch (`node-zcu-front-switch`, `node-zcu-rear-switch`) via a 2.5G internal uplink while aggregating regional CAN-FD sensors, actuators, and domain ECUs.
- **Communication Networks**:
  - `net-eth-backbone` (10G Automotive Ethernet backbone) interconnecting `node-ccu`, `node-zcu-front`, `node-zcu-rear`, and `node-ivi-display` in a Central–Front–Rear switch ring (`link-zcu-ring`), plus a 1G camera link (`link-front-camera-zcu`), enabling IEEE 802.1CB FRER protection all the way to `node-eth-switch`.
  - `net-canfd-front` and `net-canfd-rear` (5 Mbps CAN-FD zonal buses) demonstrating automatic shortest multi-hop gateway inference across Zone Controllers, alongside zero-external-load intra-Node interfaces on `node-ccu`.
- **48V / 12V Cascading & N-1 Redundant Power Distribution**:
  - Dual 48V rails (`rail-48v-primary`, `rail-48v-backup`) feeding `node-pdu-primary` and `node-pdu-secondary` with N-1 worst-case 100% redundant feeds to `node-zcu-front`, `node-zcu-rear`, and `node-ccu`.
  - Multi-level 48V → 12V DC-DC cascading (`efficiency: 0.94` for CCU, `0.92` for Zone Controller eFuse outputs) and per-mode (`sleep`, `standby`, `normal`, `peak`) dark-current limits (`mode_limits`).
- **Intentional Near-Threshold `Warning` Hotspots**:
  - `net-canfd-front`: **76.3%** bandwidth utilization (`3.8163 / 5 Mbps`, exceeding the `70.0%` network warning threshold while staying below `85.0%` error).
  - `node-ccu / part-adas-soc`: **76.0%** NPU utilization (`152.0 / 200.0 TOPS`, exceeding the `70.0%` compute warning threshold while staying below `90.0%` error).
  - `node-inverter-ecu` (**Reprogramming Budget**): **85.3%** reprogramming-time utilization (`1.28 / 1.50 min` for a `24 MB` image over `net-canfd-front` at `5 Mbps` nominal / `0.5` efficiency, exceeding the `80.0%` warning threshold while staying below `100.0%` error).

## Repository Layout

```text
ee-arch-example3/
├── arction.yaml                  # Project manifest, PowerModes, and Budget thresholds
├── teams.yaml                    # Teams (with GitHub handles) and Domains
├── logical/                      # Domain-owned LogicalFunctions and Interfaces
│   ├── adas.yaml
│   ├── body.yaml
│   ├── cockpit.yaml
│   └── powertrain.yaml
├── communication/                # PDUs, SignalMappings, bus Frames, LIN ScheduleTable, SocketConnections, and ServiceBindings
├── physical/
│   ├── nodes/                    # CCU, Zone Controllers, power distribution units, sensors, displays, ECUs
│   ├── networks/                 # Ethernet backbone, zonal CAN-FD buses and tailgate LIN
│   └── power/                    # 48V primary/backup rails and 12V cascading eFuses
├── allocations/                  # FunctionAllocations, explicit InterfaceRoutes, and DiagnosticRoutes
├── .arction/schemas/             # Exported Draft-07 JSON Schemas (from arction-cli)
├── .vscode/settings.json         # VS Code YAML schema bindings for autocomplete & validation
└── .github/
    ├── CODEOWNERS                # Auto-generated file-level team ownership rules
    └── workflows/
        ├── pr-review.yml         # Caller workflow invoking Arction's reusable PR review workflow
        └── deploy-pages.yml      # Caller workflow publishing the static GitHub Pages viewer
```

## Teams & Domains

| Domain | Team | GitHub Handle |
| :--- | :--- | :--- |
| E/E Platform & Backbone (`domain-platform`) | E/E Platform & Architecture Team | `@arction-example/ee-platform` |
| ADAS (`domain-adas`) | ADAS & Autonomous Driving Team | `@arction-example/adas` |
| Cockpit (`domain-cockpit`) | Digital Cockpit & IVI Team | `@arction-example/cockpit` |
| Body (`domain-body`) | Body & Comfort Electronics Team | `@arction-example/body` |
| Powertrain (`domain-powertrain`) | Powertrain & Energy Systems Team | `@arction-example/powertrain` |

## Validation & IDE Setup

The workflows require the `v2.7.0` tag and published CLI and Pages UI assets. Arction 2.6.0 lacks `export-matrix` and `build-pages --compare`. Until the assets are available, build both tools from a sibling Arction 2.7.0 source checkout. From this example directory, run the following in Bash with Rust, Node.js and pnpm installed.

```bash
(
  cd ../arction &&
  cargo build --locked --bin arction-cli --target-dir target &&
  pnpm install --frozen-lockfile &&
  pnpm --filter @arction/pages build
)
export PATH="$PWD/../arction/target/debug:$PATH"
export ARCTION_PAGES_UI="$PWD/../arction/apps/pages/dist"
```

Open the project in Desktop or build the Pages viewer locally. Every cross-Node Interface in `ee-arch-example3` is 100% **Packed** (PDUs, bus Frames, LIN ScheduleTable, Ethernet SocketConnections, and SOME/IP & DDS ServiceBindings), so `arction-cli check .` passes with zero errors under the default `unpacked_interface: error` rule and the Desktop **Setup Guide** shows **Communication Packing** complete. Under **Budget**, **Problems (3)** lists only the three intentional near-threshold warnings (`network_budget_warning` on `net-canfd-front`, `compute_partition_budget_warning` on `part-adas-soc`, and `reprogramming_budget_warning` on `node-inverter-ecu`). The CLI exits successfully with zero errors. Both `check --format json` and the compiled `model.json` report these warnings in the top-level `problems` array.

```bash
# Run full structural, ownership, network, power, and compute budget checks
arction-cli check .
arction-cli check . --format json

# Verify .github/CODEOWNERS matches resolved file-level entity Owners
arction-cli sync-codeowners . --check

# Regenerate .github/CODEOWNERS after adding or reassigning entities
arction-cli sync-codeowners .

# Verify or refresh exported Draft-07 JSON Schemas for VS Code YAML validation
arction-cli export-schema --out-dir .arction/schemas --check
arction-cli export-schema --out-dir .arction/schemas
```

Opening this repository in VS Code with the [YAML extension (`redhat.vscode-yaml`)](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) automatically loads `.vscode/settings.json` and provides inline autocomplete and strict typed unit-suffixed validation from `.arction/schemas/`.

## Exporting and comparing the architecture

Run these commands from the repository root with the matching CLI and unpacked Pages UI. Set `ARCTION_PAGES_UI` to the directory containing the viewer’s `index.html`.

```bash
mkdir -p ../matrix
arction-cli export-matrix . --format csv  --out ../matrix/communication-matrix.csv
arction-cli export-matrix . --format xlsx --out ../matrix/communication-matrix.xlsx
arction-cli export-matrix . --format html --out ../matrix/communication-matrix.html
arction-cli export-matrix . --format dbc  --out ../matrix/dbc
arction-cli export-matrix . --format ldf  --out ../matrix/ldf
arction-cli build-pages . --ui-bundle "$ARCTION_PAGES_UI" --out ../site --compare 7c2202c
python3 -m http.server 8000 --bind 127.0.0.1 --directory ../site
```

Open [the local viewer](http://127.0.0.1:8000/) and choose **Communication Matrix**. The static downloads include CSV, XLSX, HTML, one DBC per CAN-FD bus (`net-canfd-front` and `net-canfd-rear`) and one LDF for `net-lin-latch`. Desktop can export the same formats.

In **Version Comparison**, inspect the camera route changes since `7c2202c`, the last revision before TSN. The build needs that commit in local Git history. Omit `--compare` for a single revision or repeat it for more baselines. The reusable Pages workflow defaults to `compare: auto`, which needs tags. For this untagged project, set `compare: "7c2202c"` under the caller’s `with` block to publish that comparison.

## Pull Request Governance

Every pull request targeting `main` runs [`.github/workflows/pr-review.yml`](.github/workflows/pr-review.yml), which invokes Arction's reusable `pr-review.yml` workflow (`auto-ee-arch/arction/.github/workflows/pr-review.yml@v2.7.0`) using the pinned prebuilt `arction-cli` binary (no Rust or Node.js toolchain installation required):

- Validates the architecture (`arction-cli check`), verifies `.github/CODEOWNERS` (`arction-cli sync-codeowners --check`), and computes semantic diffs, **Budget** deltas, and impacted **Teams** (`arction-cli diff`).
- Updates a single PR comment with the three intentional warnings. Warnings allow merging. A Problem with `Error` severity or stale `CODEOWNERS` fails CI.
- Enterprise GitHub Enterprise Server (GHES) or air-gapped deployments can mirror the checksummed release artifacts internally and pass `release_base_url` (and optionally `auto_request_reviewers: true`) in the caller workflow.

## GitHub Pages Viewer Deployment

Pushes to `main` (and manual `workflow_dispatch` runs) trigger [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml), which invokes Arction's reusable `deploy-pages.yml` workflow (`auto-ee-arch/arction/.github/workflows/deploy-pages.yml@v2.7.0`) with zero Rust or Node.js toolchain installation:

- Downloads and SHA-256 verifies pinned prebuilt `arction-cli` and `arction-pages-ui` artifacts (supporting an optional `release_base_url` override for GHES or air-gapped mirrors).
- Assembles the compiled `model.json` and `arction-pages-ui` static assets into a ready-to-deploy GitHub Pages directory that loads cleanly under `/ee-arch-example3/` with the four architecture views, Communication Matrix and Version Comparison and zero external network dependencies.
- Publishes the assembled static viewer via GitHub Pages (`actions/upload-pages-artifact` and `actions/deploy-pages`).
