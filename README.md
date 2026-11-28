# Sketch to Schematic: Scanned Schematic → OrCAD Capture Design and Netlist

A tool that turns a **scanned circuit schematic** into a working **OrCAD Capture schematic**, a **PCB netlist** and **TD9 TestSequencer XML**. It works through an **MCP (Model Context Protocol) server**.

🏆 **Shortlisted as 1 of 4 teams** to visit **Qmax Test Equipment Ltd** through the Sketch to Schematic competition.

---

## Results on the Sample Scan

| Check | Result |
|---|---|
| EDIF import into OrCAD Capture 26.1 | ✅ **0 errors** |
| Connected nets matched against the scan | ✅ **76 / 76** |
| TD9 netlist | 26 parts, 433 pins |
| Netlist generation (Tools > Create Netlist > PCB) | ✅ Successful |

---

## How It Works

```
Scanned schematic
      │
      ▼
AI assistant (via MCP) ── reads part numbers, pin numbers and net names
      │
      ▼
MCP server (runs locally)
  ├─ OpenCV wire tracing
  ├─ Netlist building and checks
  ├─ OrCAD design generation from real Capture library parts
  └─ Netlist → TD9 TestSequencer XML
      │
      ▼
OrCAD Capture schematic (EDIF) + PCB netlist + TD9 XML
```

1. **Reading the scan (AI):** the assistant identifies part numbers, pin numbers and net names in the scanned image.
2. **Wire tracing (OpenCV):** the server traces the wires on the scan to find which pins connect.
3. **Building the design:** the server builds the OrCAD design from **real Capture library parts**, with a **PCB footprint on every part**. The libraries used are GATE, BUSDRIVERTRANSCEIVER, MUXDECODER, ARITHMETIC and DISCRETE.
4. **Output:** an EDIF schematic for Capture, plus the Capture netlist converted to **TD9 TestSequencer XML**.

### AI-Independent Design
The MCP server **has no AI model or API key built in** and runs entirely on your own machine. It works with **any assistant that supports MCP**, such as Claude Desktop or Antigravity. The assistant only reads the scan. The tracing, netlist building, checks and OrCAD output all run inside the server.

---

## DRC Notes
The DRC shows a few warnings on the sample, but none of them stop the netlist from being created:
- Some signals continue on other sheets, so they show up as single-node nets.
- Spare gate pins are left open, as they are on the scan.
- The IDT7210L DIP package gives a pin-type warning where its outputs are tied to ground.

---

## Current Limitations
- Handles **one sheet per scan**
- Any new part type must be **exported once from Capture** before the tool can use it

## Future Work
- Multi-sheet designs
- More part libraries
- Testing on a wider range of scans

---

## Repository Structure
```
├── mcp-server/       # MCP server, setup steps, system prompt, configs, worked example
├── sample-output/
│   ├── orcad-schematic/   # Sample sheet imported into OrCAD Capture
│   └── netlist/           # Generated PCB netlist and TD9 XML
└── README.md
```

## Setup
Full setup steps, the system prompt and ready-made config files for **Claude Desktop** and **Antigravity** are in [`mcp-server/`](mcp-server/).

## Tech Stack
- **MCP (Model Context Protocol)** server
- **OpenCV** for wire tracing
- **OrCAD Capture 26.1** (EDIF import, netlist generation)
- **TD9 TestSequencer** XML output

---

## Team
- **Abilash H**, Team Lead ([LinkedIn](https://www.linkedin.com/in/abilash-h-vitc))
- Krishna R
- Sounak Ghosh
