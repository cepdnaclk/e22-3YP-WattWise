# WattWise | Smart Adaptive Energy Optimization & Control System

![WattWise connected home concept](docs/data/cover_page.png)

**Group 04 · Third Year Project (3YP) · December 2026 – April 2027**
[Department of Computer Engineering](https://www.ce.pdn.ac.lk/), [Faculty of Engineering](https://eng.pdn.ac.lk/), University of Peradeniya

[Project website](https://cepdnaclk.github.io/e22-3YP-WattWise/) · [Proposal slides (PDF)](docs/data/wattwise-proposal.pdf) · [Project documentation](docs/README.md)

## Research question

Can room-level adaptive control reduce household energy consumption while avoiding unnecessary interruptions? Our proposed IoT prototype would combine per-appliance measurements and room conditions with rules set by the household owner.

1. **Measure** voltage, current, power and energy on four independent channels. Collect occupancy, light, temperature and humidity.
2. **Decide** whether a suspected waste event warrants action given permissions, operating constraints and restart energy.
3. **Act** through the appropriate Smart Node if switching is permitted.
4. **Verify** the energy impact and record interruptions. Compare against baseline and fixed-timer trials, accounting for monitoring overhead.

## Proposed prototype

An ESP32-S3 Main Controller would coordinate two ESP32-C3 Smart Nodes and a Room Sensor Unit over Wi-Fi. Each node would use two INA226 sensors and two logic-level MOSFET switching channels. Demonstrations are limited to low-voltage DC loads such as a 12 V fan and LED strip.

The proposed stack uses C/C++ and ESP-IDF, HTTP and JSON, local logging and a React dashboard with manual override. Occupancy estimation using machine learning is future work. No experimental results are available yet.

The initial estimate covers the controller (LKR 4,600) and one node (LKR 5,600), totalling **LKR 10,200**. A second identical node brings the estimate to LKR 15,800 before the unpriced Room Sensor Unit.

## Team

| Registration | Student | Email |
| --- | --- | --- |
| E/22/330 | R. Shathursima | [e22330@eng.pdn.ac.lk](mailto:e22330@eng.pdn.ac.lk) |
| E/22/385 | S. Sulakshan | [e22385@eng.pdn.ac.lk](mailto:e22385@eng.pdn.ac.lk) |
| E/22/373 | L. Sharmilan | [e22373@eng.pdn.ac.lk](mailto:e22373@eng.pdn.ac.lk) |
| E/22/193 | S. Kishonithan | [e22193@eng.pdn.ac.lk](mailto:e22193@eng.pdn.ac.lk) |

Supervised by [Ms. Yasodha Vimukthi](mailto:yasodhav@eng.pdn.ac.lk).

## Website maintenance

The GitHub Pages source is `docs/`. Jekyll renders `docs/README.md` at `index.html` using the department's remote home layout. The local head include supplies metadata and loads `wattwise.css`. Keep contacts and image filenames in `docs/data/index.json` consistent with the page.

With Jekyll and the GitHub Pages plugins installed, run `jekyll serve --source docs --destination docs/_site` from the repository root. The site requires no frontend bundle.
