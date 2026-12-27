---
layout: home
permalink: index.html
repository-name: e22-3YP-WattWise
title: "Smart Adaptive Energy Optimization & Control System"
---

<article class="ww" markdown="0" id="project">
  <img class="cover" src="data/cover_page.png" width="2172" height="724" alt="WattWise concept illustration of a home with an energy monitoring signal">
  <header>
    <p class="label">Team WattWise · Group 04 · Third Year Project (3YP)</p>
    <h1>{{ page.title | escape }}</h1>
    <p class="lead">Can a household save energy by switching off a load without interrupting someone who still needs it?</p>
    <p>We propose a room-level IoT system that combines appliance measurements with occupancy and environmental data. The aim is to detect waste, act within the household owner's rules and measure the net energy saved with minimal disruption.</p>
    <p><strong>Proposal</strong> · December 2026 – April 2027 · 12 V DC demonstration</p>
  </header>

  <nav aria-label="Project sections">
    <a href="#introduction">Motivation</a>
    <a href="#solution-architecture">Control loop</a>
    <a href="#hardware-design">Hardware</a>
    <a href="#software-design">Software</a>
    <a href="#design">Design</a>
    <a href="#detailed-budget">Budget</a>
    <a href="#implementation-plan">Timeline</a>
    <a href="#testing">Validation</a>
    <a href="#conclusion">Future work</a>
    <a href="#team">Team</a>
    <a href="#links">Resources</a>
  </nav>

  <section id="introduction">
    <p class="label">01 / Motivation</p>
    <h2>When is switching worthwhile?</h2>
    <p>A fan left running in an empty room may waste energy. But someone sitting still can look absent to a motion sensor, and restarting a device can consume part of the energy saved. Owners need to see why a load was flagged and decide which actions are acceptable.</p>
    <div class="compare">
      <div><h3>Monitoring dashboards</h3>Consumption histories help owners find patterns. A reporting-only setup leaves the decision and action to the owner.</div>
      <div><h3>Timers and smart plugs</h3>Schedules work well for predictable routines. A fixed timer cannot respond to a change in occupancy. Some smart plugs support additional automation.</div>
      <div><h3>WattWise proposal</h3>Combine live room context and channel readings, check permissions and restart costs, then compare actual energy use and interruptions with a baseline.</div>
    </div>
  </section>

  <section id="solution-architecture">
    <p class="label">02 / Integrated system</p>
    <h2 id="system-workflow">A control loop for each appliance</h2>
    <p>The Main Controller would coordinate two Smart Nodes, monitoring four channels independently. The current scope covers room-level energy monitoring, intelligent waste detection and controlled adaptive load management.</p>
    <figure class="loop">
      <ol>
        <li><h3>Measure</h3>Read voltage, current, power and energy alongside occupancy, temperature, humidity and light.</li>
        <li><h3>Decide</h3>Check suspected waste against owner permissions, operating constraints and estimated restart energy.</li>
        <li><h3>Act</h3>Send a permitted switching command to the Smart Node responsible for that channel.</li>
        <li><h3>Verify</h3>Measure consumption after switching, log the outcome and evaluate net savings and interruptions.</li>
      </ol>
      <figcaption>↶ New measurements feed the next decision</figcaption>
    </figure>
  </section>

  <section id="hardware-and-software-designs">
    <p class="label">03 / Hardware architecture</p>
    <h2 id="hardware-design">One room, two nodes, four channels</h2>
    <figure class="network">
      <div class="pair">
        <div><h3>Room Sensor Unit</h3>PIR motion · mmWave presence<br>DHT22 temperature and humidity · BH1750 ambient light
          <strong>↓ Room readings over Wi-Fi</strong>
        </div>
        <div><h3>Owner’s dashboard</h3>View live readings and action history. Set permissions or override automation.
          <strong>↕ Settings and status over Wi-Fi</strong>
        </div>
      </div>
      <div class="hub"><h3>Kit 1 · Main Controller · ESP32-S3</h3>Data processing · rule engine · local web server · configuration and logging</div>
      <strong>↓ Switching commands &nbsp; · &nbsp; Wi-Fi &nbsp; · &nbsp; ↑ Channel measurements</strong>
      <div class="pair">
        <div><h3>Kit 2 · Smart Node 01</h3>ESP32-C3 · channels 1 and 2</div>
        <div><h3>Kit 3 · Smart Node 02</h3>ESP32-C3 · channels 3 and 4</div>
      </div>
      <strong>↓ Logic-level MOSFET switching &nbsp; · &nbsp; ↑ INA226 voltage and current</strong>
      <div class="loads">Demonstration loads · 12 V DC fan and 12 V LED strip</div>
      <figcaption>Each node has two independent sensing and switching channels with local safety checks. After an action, the node returns fresh load readings to the controller for verification.</figcaption>
    </figure>
  </section>

  <section id="software-design">
    <p class="label">04 / Software architecture</p>
    <h2>From sensors to the local dashboard</h2>
    <ol class="flow"><li>Sense</li><li>Analyse</li><li>Decide</li><li>Control</li><li>Verify</li><li>Monitor</li></ol>
    <dl>
      <dt>Embedded firmware</dt><dd>C/C++ with ESP-IDF on the ESP32 kits. Sensor interfaces include I²C, UART and GPIO.</dd>
      <dt>Communication</dt><dd>Smart Nodes and the Room Sensor Unit would send JSON readings over HTTP via Wi-Fi. Nodes receive channel commands from the controller.</dd>
      <dt>Central processing</dt><dd>The ESP32-S3 rule engine would evaluate context and permissions. Its local web server would serve the dashboard and retain configuration, energy logs and action history locally.</dd>
      <dt>Browser interface</dt><dd>HTML, CSS, JavaScript and React for the proposed dashboard.</dd>
    </dl>
    <h3>What household owners could do</h3>
    <ul>
      <li>Monitor live appliance and room energy use alongside occupancy and environmental conditions.</li>
      <li>Assign appliances to channels, define control permissions and manually override an action.</li>
      <li>Receive waste notifications, review control history and compare consumption and savings in charts.</li>
    </ul>
  </section>

  <section id="safety-features--emergency-controls">
    <p class="label">05 / Design considerations</p>
    <h2 id="design">Limits on automatic control</h2>
    <dl>
      <dt>Electrical safety and compatibility</dt><dd>Limit trials to compatible low-voltage DC loads. Check channel ratings, fuses, supplies and enclosures before testing.</dd>
      <dt>Accuracy and efficiency</dt><dd>Calibrate each channel against a reference instrument. Measure and minimize the energy used by sensing, processing and communication.</dd>
      <dt>Adaptive decisions</dt><dd>Use room conditions, device constraints and restart costs to avoid unnecessary switching. Respect owner permissions and manual overrides.</dd>
      <dt>Communication and failure handling</dt><dd>Test dropped messages and stale data. Withhold automatic action when readings are unreliable and check local safeguards during link loss.</dd>
      <dt>Cost and scalability</dt><dd>Track the added cost, power demand and communication load of each two-channel node.</dd>
    </dl>
  </section>

  <section id="detailed-budget">
    <p class="label">06 / Components and budget</p>
    <h2>Initial configuration</h2>
    <table>
      <caption>Proposal estimates in LKR for one controller and one two-channel node</caption>
      <thead><tr><th scope="col">Component</th><th scope="col">Qty</th><th scope="col">Unit</th><th scope="col">Total</th></tr></thead>
      <tbody>
        <tr><td>ESP32-S3</td><td>1</td><td>1,800</td><td>1,800</td></tr>
        <tr><td>0.96″ I²C OLED display</td><td>1</td><td>700</td><td>700</td></tr>
        <tr><td>5 V USB adapter and cable</td><td>1</td><td>800</td><td>800</td></tr>
        <tr><td>Buttons, status LEDs and resistors</td><td>Set</td><td>300</td><td>300</td></tr>
        <tr><td>Hub enclosure and prototyping board</td><td>1</td><td>1,000</td><td>1,000</td></tr>
        <tr class="subtotal"><th scope="row" colspan="3">Main Controller</th><td>4,600</td></tr>
        <tr><td>ESP32-C3</td><td>1</td><td>800</td><td>800</td></tr>
        <tr><td>INA226 DC power sensors</td><td>2</td><td>400</td><td>800</td></tr>
        <tr><td>Logic-level MOSFET drivers</td><td>2</td><td>600</td><td>1,200</td></tr>
        <tr><td>LM2596 buck converters</td><td>2</td><td>300</td><td>600</td></tr>
        <tr><td>Fuses, terminal blocks, enclosure and wiring</td><td>Set</td><td>2,200</td><td>2,200</td></tr>
        <tr class="subtotal"><th scope="row" colspan="3">One Smart Node</th><td>5,600</td></tr>
      </tbody>
      <tfoot><tr><th scope="row" colspan="3">Initial subtotal</th><td>10,200</td></tr></tfoot>
    </table>
    <p><strong>Full architecture estimate pending.</strong> At the same unit cost, a second Smart Node adds LKR 5,600, bringing the controller and two nodes to LKR 15,800. The Room Sensor Unit still needs a cost estimate before we can publish a final total.</p>
  </section>

  <section id="implementation-plan">
    <p class="label">07 / Implementation plan</p>
    <h2>Proposed timeline</h2>
    <dl class="timeline">
      <dt>December 2026</dt><dd>Plan the system and build a proof of concept for one DC channel.</dd>
      <dt>January 2027</dt><dd>Develop the two-channel Smart Node, power supplies and safe enclosures.</dd>
      <dt>February 2027</dt><dd>Build the interfaces, communication, logging and control policies. Collect labelled occupancy data.</dd>
      <dt>March 2027</dt><dd>Calibrate sensors, validate measurements and repeat comparative trials.</dd>
      <dt>April 2027</dt><dd>Complete packaging, documentation, demonstration and project defence.</dd>
    </dl>
  </section>

  <section id="testing">
    <p class="label">08 / Testing and validation</p>
    <h2>How will we measure net savings?</h2>
    <p>We plan to repeat the same load and occupancy scenarios under baseline operation, fixed timers and adaptive control. Each observation window should include any restart. These experiments are planned, and no savings have been verified.</p>
    <ul>
      <li><strong>Measurement accuracy.</strong> Compare voltage, current and accumulated watt-hours against reference readings on each channel.</li>
      <li><strong>Detection reliability.</strong> Compare occupancy decisions with labelled observations. Count false waste alerts and unnecessary interruptions.</li>
      <li><strong>Control reliability.</strong> Record missed messages, switching response time and whether measured load changes match commands.</li>
      <li><strong>Energy balance.</strong> Compare total watt-hours over equal intervals, including monitoring overhead and restart consumption exactly once. Report savings alongside interruption counts.</li>
    </ul>
    <h3 id="conclusion">Future work</h3>
    <p>Later work could combine environmental sensors more closely and explore occupancy estimation with Python and scikit-learn. Further steps include certified 230 V AC and industrial interfaces, scaling to whole buildings with multiple nodes, long-term field trials and return-on-investment evaluation.</p>
  </section>

  <section id="team">
    <p class="label">09 / Group 04</p>
    <h2>Team WattWise</h2>
    <p>Department of Computer Engineering, Faculty of Engineering, University of Peradeniya</p>
    <div class="people">
      <div>
        <img src="images/e22330.jpg" loading="lazy" width="305" height="305" alt="Portrait of R. Shathursima">
        <h3>R. Shathursima</h3>E/22/330<br><a href="mailto:e22330@eng.pdn.ac.lk">e22330@eng.pdn.ac.lk</a>
      </div>
      <div>
        <img src="images/e22385.jpg" loading="lazy" width="305" height="305" alt="Portrait of S. Sulakshan">
        <h3>S. Sulakshan</h3>E/22/385<br><a href="mailto:e22385@eng.pdn.ac.lk">e22385@eng.pdn.ac.lk</a>
      </div>
      <div>
        <img src="images/e22373.jpg" loading="lazy" width="305" height="305" alt="Portrait of L. Sharmilan">
        <h3>L. Sharmilan</h3>E/22/373<br><a href="mailto:e22373@eng.pdn.ac.lk">e22373@eng.pdn.ac.lk</a>
      </div>
      <div>
        <img src="images/e22193.jpg" loading="lazy" width="305" height="305" alt="Portrait of S. Kishonithan">
        <h3>S. Kishonithan</h3>E/22/193<br><a href="mailto:e22193@eng.pdn.ac.lk">e22193@eng.pdn.ac.lk</a>
      </div>
    </div>
    <p><strong>Supervisor</strong> · <a href="mailto:yasodhav@eng.pdn.ac.lk">Ms. Yasodha Vimukthi</a></p>
  </section>

  <section id="links">
    <h2>Documentation and references</h2>
    <p><a href="data/wattwise-proposal.pdf" download>Download the project proposal (PDF, 26 MB)</a> · <a href="https://github.com/cepdnaclk/e22-3YP-WattWise">Project repository</a></p>
    <p>Technical references include the <a href="https://www.ti.com/product/INA226">Texas Instruments INA226 specifications</a> and the <a href="https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/index.html">Espressif ESP-IDF guide for ESP32-S3</a>.</p>
    <footer>WattWise · <a href="https://www.ce.pdn.ac.lk/">Department of Computer Engineering</a> · <a href="https://eng.pdn.ac.lk/">Faculty of Engineering</a></footer>
  </section>
</article>
