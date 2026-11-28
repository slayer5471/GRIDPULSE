# GRIDPULSE — Smart Grid Monitoring and Energy Management Prototype

GRIDPULSE explores a software platform for combining electrical-network simulation, transformer and battery monitoring, energy analytics and an engineering dashboard. It is an interdisciplinary project connecting electrical engineering, software development and energy systems.

> **Project status:** The project describes a concept and prototype direction, not a validated power-grid digital twin or a production control system.
>
> **Repository publication note (checked November 28, 2026):** The default branch currently exposes `README.md` and `gridpulse_final.zip`; the source tree is not directly browsable at the repository root. The archive must be extracted and its contents checked before reviewers can reproduce the application.

## Project concept

GRIDPULSE is organized around three cooperating parts:

1. **Electrical Circuit Editor:** A workspace for configuring electrical components and constructing a network model.
2. **Engineering Control Center:** A dashboard for visualizing available simulation telemetry, transformer indicators, battery information, events and energy analytics.
3. **Backend:** A FastAPI service intended to exchange simulation state and telemetry between the two interfaces.

The architecture is designed to support a two-computer demonstration, with the simulation/editor on one machine and the monitoring dashboard on another.

## Proposed capabilities

### Electrical Circuit Editor
- Add and configure electrical components.
- Edit circuit topology.
- Validate supported network structures.
- Run the simulation methods that are actually implemented in the extracted source.
- Visualize power-flow or power-balance results where supported.

### Engineering Control Center
- Display transformer and network indicators.
- View available energy-flow and battery information.
- Review alarms and events.
- Explore charts, historical views and engineering scenarios.

### Solarex
A solar-planning component is intended to estimate rooftop PV requirements, costs and potential savings. See the [separate SOLAREX repository](https://github.com/slayer5471/SOLAREX) for its browser-based calculator.

### GRIDPULSE AI
The project includes an AI assistant concept for querying system information. Its actual functionality depends on the model, API integration and data grounding present in the extracted source. A chat interface alone is not evidence of a validated engineering assistant.

## Repository contents and extraction

The GitHub repository currently contains:

```text
GRIDPULSE/
├── README.md
└── gridpulse_final.zip
```

Clone and extract the archive:

```bash
git clone https://github.com/slayer5471/GRIDPULSE.git
cd GRIDPULSE
unzip gridpulse_final.zip -d extracted
find extracted -maxdepth 4 -type f
```

The expected source layout described by the project is:

```text
GRIDPULSE/
├── laptop-a/
├── laptop-b/
├── backend/
│   ├── main.py
│   ├── engine.py
│   ├── simulation/
│   └── requirements.txt
├── run_backend.sh
├── run_backend.ps1
├── package.json
├── LAPTOP_A_README.md
└── LAPTOP_B_README.md
```

Treat this as a target/expected layout until it has been compared with the archive. Publishing the actual directories directly in Git would make the project much easier to inspect, test and contribute to.

## Local setup

After extraction, move into the directory containing the relevant `package.json` and install the frontend dependencies:

```bash
npm install
```

The documented launch commands are:

```bash
npm run dev:laptop-a
npm run dev
```

The intended development URLs are:

- Circuit editor: `http://localhost:3001`
- Engineering control center: `http://localhost:3002`

In a separate terminal, install backend dependencies in the directory containing `requirements.txt` and start the API using the supplied platform script:

**Linux / macOS**
```bash
./run_backend.sh
```

**Windows PowerShell**
```powershell
.\run_backend.ps1
```

The documented backend port is `8000`; the API documentation is expected at `http://localhost:8000/docs`. Verify the commands and paths against the extracted archive before treating them as a reproducible setup.

## Two-computer demonstration

The intended layout is:

- Machine A runs the circuit editor and the backend/simulation service.
- Machine B runs the engineering dashboard.
- The dashboard's API and WebSocket URLs point to the reachable LAN address of Machine A.

Use the archive's `.env.example` if one is provided. The original documentation describes:

```text
VITE_API_URL=http://<BACKEND-LAN-IP>:8000
VITE_WS_URL=ws://<BACKEND-LAN-IP>:8000/ws/telemetry
```

Replace the placeholder with the backend machine's LAN address. Only expose the ports required for the demonstration, and do not expose an unauthenticated control API to an untrusted network.

## Validation and safety

Electrical simulation results must be validated against appropriate engineering models, reference cases and known expected values. A visual circuit editor or a moving dashboard is not proof of correct electrical calculations.

Before making any real-world claim:

- Identify which components and equations are implemented.
- Add reference test circuits with expected numerical results.
- Test power balance, units, boundary cases and invalid topologies.
- Document the simulation solver and its limitations.
- Separate simulated telemetry from measurements collected from physical equipment.
- Do not connect the prototype to real switching, protection or grid-control equipment.
- Require qualified engineering review and safety controls before any hardware integration.

This project is for academic demonstration and exploration. It is not a certified grid monitoring, protection or control product.

## Recommended improvements

1. Publish the real source directories instead of an archive-only repository.
2. Add screenshots of the circuit editor, monitoring dashboard and a completed simulation.
3. Include a sample network with known expected results and a reproducible run log.
4. Add unit and integration tests for simulation calculations and API/WebSocket messaging.
5. Label every interface feature as implemented, partial or planned.
6. Document the AI assistant's actual model, data sources and safeguards.
7. Add a clear team/contributor section and project license.

## License

No repository-level license is currently present. Add an explicit license before allowing others to reuse or redistribute the project.
