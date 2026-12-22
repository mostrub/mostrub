<p align="center">
  <a href="https://marcstrub.com">
    <img src="./profile/codex-hero.jpg" alt="Marc Strub — de motu et mente · Head of OT, IT & ISM · Switzerland" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://marcstrub.com"><strong>marcstrub.com</strong> ↗</a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://iiot.marcstrub.com"><strong>iiot.marcstrub.com</strong> ↗</a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://linkedin.com/in/marcstrub/"><strong>LinkedIn</strong> ↗</a>
  &nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="mailto:mstrub@icloud.com"><strong>mstrub@icloud.com</strong></a>
</p>

---

### I. About

> *&ldquo;If a tool fails at 03:00 on the night shift, it still has work left.&rdquo;*

I have spent over **twenty years** in **Swiss precision manufacturing**. I started on the shop floor working with **PLCs and SCADA**, and today I lead **OT, IT &amp; Information Security Management**. Most of my time goes into keeping production lines running, keeping networks clean for audits, and building data tools operators actually want to open during a shift.

<p align="center">
  <a href="https://marcstrub.com">
    <img src="./profile/codex-plates-triptych.jpg" alt="Systems & Physics · MQTT & Event Flow · Security as Craft" width="100%" />
  </a>
</p>

---

### II. Industrial IoT &amp; Local AI Architecture

<p align="center">
  <a href="https://iiot.marcstrub.com">
    <img src="./profile/codex-iiot-strip.jpg" alt="Codex IIoT — iiot.marcstrub.com" width="100%" />
  </a>
</p>

| Plane | Focus | What It Guarantees |
| :--- | :--- | :--- |
| **L0&ndash;L2 &middot; Field** | PLCs &middot; SCADA &middot; OPC UA &middot; Edge Spool | Local disk buffering and late acknowledgement so short drops leave zero data gaps. |
| **L3 &middot; Backbone** | MQTT / EMQX &middot; ISA-95 Unified Namespace | Lines publish once upward. Analytics subscribe from their own side without reaching back onto the floor. |
| **L3.5 &middot; Boundary** | IEC 62443 DMZ &middot; ISM &middot; Least Privilege | Separate OS identities for writes and read-only queries, strict SQL guards, and straightforward audits. |
| **L4 &middot; Analytics** | Columnar Parquet &middot; SPC / CUSUM &middot; Local AI | ZSTD compression, snapshot isolation, and **offline sandboxed local AI** tied directly to source records. |

---

### III. Six Engineering Notes

Full essays with plates on **[marcstrub.com](https://marcstrub.com)**:

1. **Systems &amp; Physics** (*pondus et tempus*) &mdash; Check timing, inertia, and failure modes before writing code.
2. **MQTT &amp; Event Flow** (*aqua non perit*) &mdash; A short network drop should never erase what the line produced.
3. **Scale &amp; Compression** (*minus sed densius*) &mdash; Storing less wasted overhead beats throwing bigger servers at slow queries.
4. **Security as Craft** (*limes et custodia*) &mdash; Tight permissions make systems easier to read and run.
5. **Sovereign Local AI** (*veritas ex fonte*) &mdash; A useful answer points back to the exact query and source behind it.
6. **Precision &amp; Simplicity** (*ratio aurea*) &mdash; Every chart, line, and control on screen should justify why it is there.

---

### IV. Core Stack &amp; Public Work

| Area | Tools &amp; Topics |
| :--- | :--- |
| **Telemetry &amp; OT** | `MQTT` &middot; `EMQX` &middot; `OPC UA` &middot; `SCADA` &middot; `PLC` &middot; `ISA-95` &middot; `OT/IT Segmentation` |
| **Data &amp; Metrology** | `Columnar Lakehouse` &middot; `ZSTD Parquet` &middot; `Snapshot Isolation` &middot; `PostgreSQL` &middot; `SPC / CUSUM` |
| **Systems &amp; UI** | `TypeScript` &middot; `React` &middot; `Python` &middot; `Rust` &middot; `Go` &middot; `Data Visualization` |
| **Security &amp; AI** | `IEC 62443` &middot; `ISM` &middot; `Industrial IAM` &middot; `Offline Local Inference` &middot; `OS Sandboxing` |

- **[marcstrub.com](https://marcstrub.com)** &mdash; Interactive 3D Renaissance Codex with portrait etching and engineering notes.
- **[iiot.marcstrub.com](https://iiot.marcstrub.com)** &mdash; Interactive 3D ISA-95 signal tower with flyball governor and Archimedes screw.
- **[devolio](https://github.com/mostrub/devolio)** &middot; **[web-check](https://github.com/mostrub/web-check)** &middot; **[Kiddo.marcstrub.com](https://github.com/mostrub/Kiddo.marcstrub.com)** &mdash; Selected public builds.

---

### V. Telemetry

<p align="center">
  <img src="./profile/stats.svg" alt="GitHub Stats" height="162" />
  &nbsp;
  <img src="./profile/top-langs.svg" alt="Top Languages" height="162" />
</p>

<p align="center">
  <sub><em>Omnia in mensura et numero et pondere.</em> &nbsp;&middot;&nbsp; Switzerland.</sub>
</p>
