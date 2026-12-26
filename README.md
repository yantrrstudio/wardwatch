# WardWatch

A synthetic-data administrative workflow lab and review dashboard by Yantrr Studio.

**Simulation only. Not for clinical use.** No real patient records, clinical decisions,
diagnosis, treatment, triage, or live notifications. Scenario labels are fixed
fictional fixtures; the summary is deterministic, not AI inference.

- [Portfolio case study](https://yantrrstudio.vercel.app/projects/wardwatch/)
- [Interactive disconnected demo](https://yantrrstudio.vercel.app/demos/wardwatch/)

## Inspection

`dashboard/` is the complete disconnected HTML/CSS/JS demonstration shipped in
the portfolio. Serve the directory locally to inspect navigation, simulated
review actions, details, audit records and reset. It contains no backend endpoint
or credentials and makes no external requests.

`workflows/` contains two inactive n8n import templates (synthetic intake and
protected read-only snapshot), a separately verified synthetic snapshot, and
setup notes. The private operational dashboard and secrets are not included.
The public interactive dashboard is a separate browser-only sample.

`screenshots/` shows the fictional demo views. No real patient or client data.

![Overview](screenshots/overview.webp)
![Review queue](screenshots/queue.webp)
![Record details](screenshots/detail.webp)
![Activity log](screenshots/audit.webp)

## License

Inspection only. All original materials are reserved under [LICENSE](LICENSE).
This is not an open-source or production-ready clinical repository.
