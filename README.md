# DesignDuo - AI Image Generation for Sticker Duo

ComfyUI-based AI image generation service for creating unique sticker designs.

**Status:** 🚧 Planned (Phase 1)  
**Infrastructure:** https://github.com/HoneyDuoDevelopments/honey-duo-infrastructure

---

## Overview

GPU-powered image generation service utilizing RTX 3090 for creating high-quality sticker designs for the Sticker Duo e-commerce platform.

### Key Features (Planned)
- ComfyUI web interface
- API wrapper for programmatic access
- Batch processing queue
- Multiple model support (SDXL, LoRAs)
- Integration with Sticker Duo platform

---

## Technology Stack

**Planned:**
- **ComfyUI:** Stable Diffusion interface
- **Backend:** Python (FastAPI/Flask)
- **GPU:** RTX 3090 (24GB VRAM)
- **Models:** SDXL, custom LoRAs for sticker styles
- **Queue:** Redis or similar for batch jobs

---

## Integration

**Infrastructure Integration:**
- Monitoring via Uptime Kuma, Prometheus, Grafana
- Logging via Loki
- Secrets via Vaultwarden
- External access via Cloudflare tunnel

See integration docs in infrastructure repo: `ubuntu/design-duo/`

---

## Development Status

This repository is a **placeholder** for Phase 1 development.

**Current Phase:** Phase 0 (Infrastructure foundation)  
**Next Steps:** ComfyUI setup and GPU optimization

---

## Related Repositories

- [Infrastructure](https://github.com/HoneyDuoDevelopments/honey-duo-infrastructure) - Monitoring, secrets, deployment
- [Sticker Duo](https://github.com/HoneyDuoDevelopments/sticker-duo) - E-commerce platform (future)

---

## License

Private - Business Use Only
