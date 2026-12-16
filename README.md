<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Saieshwar P | Embedded Firmware & EV BMS Engineer</title>
  <style>
    :root { --bg: #0b0f17; --card: #131a26; --border: #223046; --accent: #38bdf8; --green: #34d399; --text: #e2e8f0; --muted: #94a3b8; }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, sans-serif; }
    body { background: var(--bg); color: var(--text); line-height: 1.6; padding: 2rem 1rem; }
    .container { max-width: 920px; margin: 0 auto; }
    header { border-bottom: 1px solid var(--border); padding-bottom: 1.5rem; margin-bottom: 2rem; }
    h1 { font-size: 2rem; color: #fff; }
    .subtitle { color: var(--accent); font-weight: 600; margin: 0.3rem 0 0.8rem; }
    .links a { color: var(--text); text-decoration: none; border: 1px solid var(--border); padding: 0.35rem 0.8rem; border-radius: 6px; font-size: 0.88rem; margin-right: 0.5rem; display: inline-block; margin-top: 0.4rem; }
    .links a:hover { border-color: var(--accent); color: var(--accent); }
    h2 { font-size: 1.25rem; color: #fff; margin: 2rem 0 1rem; border-left: 3px solid var(--accent); padding-left: 0.6rem; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1rem; }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 10px; padding: 1.2rem; }
    .card h3 { font-size: 1.05rem; color: #fff; margin-bottom: 0.4rem; }
    .card p { font-size: 0.9rem; color: var(--muted); margin-bottom: 0.8rem; }
    .tags span { background: #1e293b; color: var(--green); font-size: 0.78rem; padding: 0.2rem 0.55rem; border-radius: 4px; margin-right: 0.35rem; display: inline-block; margin-bottom: 0.3rem; font-family: monospace; }
    .highlight { color: var(--green); font-weight: 600; font-size: 0.85rem; }
    footer { margin-top: 3rem; padding-top: 1rem; border-top: 1px solid var(--border); color: var(--muted); font-size: 0.85rem; text-align: center; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Saieshwar P</h1>
      <div class="subtitle">Embedded Firmware Engineer &bull; ARM Cortex-M / STM32 &bull; EV BMS &amp; Industrial IoT</div>
      <p style="color: var(--muted); font-size: 0.95rem;">2026 B.Tech ECE Graduate (SASTRA University) | Firmware Trainee at Vector India, Bengaluru. Focused on register-level Embedded C, peripheral device drivers, CAN/Modbus telemetry, and hardware-software fault debugging.</p>
      <div class="links">
        <a href="mailto:Saieshwarsai2005@gmail.com">Saieshwarsai2005@gmail.com</a>
        <a href="https://linkedin.com/in/saieshwar2005" target="_blank">LinkedIn</a>
        <a href="https://github.com/saieshwarsai2005-dot" target="_blank">GitHub</a>
        <a href="tel:+919043634446">+91 9043634446</a>
      </div>
    </header>

    <h2>Core Technical Skills</h2>
    <div class="tags">
      <span>Embedded C</span><span>C (Pointers &amp; Memory)</span><span>STM32 (ARM Cortex-M)</span><span>ARM7 (LPC21xx)</span>
      <span>CAN Bus</span><span>Modbus RTU/TCP</span><span>UART / SPI / I2C</span><span>NVIC / Timers / ADC / PWM</span>
      <span>EV BMS (SOC &amp; Balancing)</span><span>STM32CubeIDE</span><span>Keil &micro;Vision4</span><span>LabVIEW</span>
      <span>Oscilloscope &amp; Logic Analyzer</span><span>Linux &amp; Git</span>
    </div>

    <h2>Engineering Projects &amp; Internship Proof</h2>
    <div class="grid">
      <div class="card">
        <h3>EV BMS &amp; Charger RFID Fault Debugging</h3>
        <div class="highlight">Bajaj Centre for Advanced Studies &amp; Research</div>
        <p>Built a real-time Li-ion battery telemetry testbed (voltage, current, temp, SOC), passive cell balancing, OV/UV/thermal fault protection, and CAN diagnostics. Debugged and resolved an EV charger RFID/payment-card communication fault.</p>
        <div class="tags"><span>EV BMS</span><span>CAN Bus</span><span>RFID Debug</span><span>Telemetry</span></div>
      </div>

      <div class="card">
        <h3>CCS-2 Smart EV Charging &amp; BMS Prototype</h3>
        <div class="highlight">Dual-Voltage 48V / 72V Architecture</div>
        <p>Programmed STM32 Nucleo for multi-sensor acquisition, CC-CV charging profiles, contactor switching, and hardware OV/short-circuit cutoffs with a real-time LabVIEW UART diagnostic GUI.</p>
        <div class="tags"><span>STM32</span><span>Embedded C</span><span>CC-CV</span><span>LabVIEW</span></div>
      </div>

      <div class="card">
        <h3>Smart HVAC &amp; Industrial IoT Monitoring</h3>
        <div class="highlight">Industrial Telemetry &amp; Control</div>
        <p>Integrated PLCs, microcontrollers, and multi-sensor arrays with automated Modbus register polling, structured fault diagnostics, and closed-loop temperature/pressure threshold control.</p>
        <div class="tags"><span>Modbus</span><span>PyModbus</span><span>PLC</span><span>Industrial IoT</span></div>
      </div>

      <div class="card">
        <h3>Bare-Metal Drivers &amp; Systems C</h3>
        <div class="highlight">Vector India &amp; Open-Source C</div>
        <p>Register-level GPIO, Timer, Interrupt, UART/SPI/I2C drivers verified with oscilloscopes &amp; logic analyzers, plus a modular C Preprocessor and linked-list record engine.</p>
        <div class="tags"><span>ARM7 LPC21xx</span><span>Bitwise C</span><span>Makefile</span><span>Data Structures</span></div>
      </div>
    </div>

    <footer>Built by Saieshwar P &bull; Bengaluru, Karnataka, India &bull; Open to Immediate Joining</footer>
  </div>
</body>
</html>
