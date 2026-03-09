<p align="center">
  <a href="https://saturnis.io">
    <img src="https://saturnis.io/mark.svg" alt="Saturnis" width="120" />
  </a>
</p>

<h3 align="center">Manufacturing software, built in the open.</h3>

<p align="center">
  Self-hosted SPC and serialization for regulated manufacturing.<br />
  Source-available. No per-seat fees. No vendor lock-in.
</p>

<p align="center">
  <a href="https://saturnis.io">Website</a> &middot;
  <a href="https://saturnis.io/pricing">Pricing</a> &middot;
  <a href="https://saturnis.io/cassini">Cassini</a> &middot;
  <a href="https://saturnis.io/ephemeris">Ephemeris</a>
</p>

---

### Products

| | Product | What it does | License | Status |
|---|---------|-------------|---------|--------|
| **[Cassini](https://github.com/saturnis-io/cassini)** | Statistical Process Control | Control charts, capability analysis, Nelson rules, and computation transparency for quality engineers. | AGPL-3.0 | **Available** |
| **[Ephemeris](https://github.com/saturnis-io/ephemeris)** | Serialization & Track-and-Trace | Product genealogy from raw material to shipment. MQTT ingestion, EPCIS 2.0 query interface. | Apache-2.0 | Coming 2026 |

---

### Cassini at a glance

A complete SPC platform you deploy on your own infrastructure. Every calculation auditable. Every chart explainable.

- **10+ chart types** — X-bar & R, X-bar & S, I-MR, CUSUM, EWMA, p, np, c, u, short-run
- **All 8 Nelson rules** — individually configurable per chart
- **Capability analysis** — Cp, Cpk, Pp, Ppk, Cpm with full computation traceability
- **"Show Your Work"** — click any statistical value to see the formula, steps, and AIAG citation
- **300+ REST API endpoints** — build integrations with your MES, ERP, or LIMS
- **MQTT / Sparkplug B** — real-time data ingestion from industrial IoT
- **Your database** — SQLite, PostgreSQL, MySQL, or MSSQL
- **ISA-95 compliant** — equipment hierarchy that matches how your plant operates

```bash
docker compose up -d
```

Free forever under AGPL-3.0. [Commercial licenses](https://saturnis.io/pricing) add OPC-UA, gage bridges, electronic signatures (21 CFR Part 11), MSA/Gage R&R, and dedicated support.

---

### Why Saturnis?

Legacy SPC tools charge per-seat, lock your data in proprietary formats, and require vendor consultants to configure.

| Legacy SPC | Saturnis |
|-----------|----------|
| Per-seat licensing | One license, unlimited users |
| Proprietary database | SQLite, PostgreSQL, MySQL, MSSQL — your choice |
| Black-box calculations | Click any value, see the math |
| Cloud-only | Your servers, your data |

---

### Get in touch

- **Website** — [saturnis.io](https://saturnis.io)
- **Email** — [hello@saturnis.io](mailto:hello@saturnis.io)
- **Ephemeris early access** — [hello@saturnis.io](mailto:hello@saturnis.io?subject=Ephemeris%20Early%20Access)
