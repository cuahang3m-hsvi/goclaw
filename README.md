# HS3M GoClaw deployment

Deployment notes and local patch for the personal assistant Trợ lý 3 Miền.

- Upstream: https://github.com/nextlevelbuilder/goclaw
- Pinned source: `78313fe1b2d8b1aa7f589e393f6f4bd1ed05cf21`
- Dashboard: https://setuptele.app3m.online
- Telegram: https://t.me/cuahang3m_bot

The consolidation toggle patch adds `GOCLAW_CONSOLIDATION_ENABLED=false` to disable automatic episodic/semantic/dreaming processing while preserving stored session history. It does not disable every possible background model request or guarantee one API request per user message.

Keep credentials, runtime data, database dumps and conversation records outside this repository. No GitHub Actions deployment or repository-to-VPS access has been configured yet.

This is a deployment companion repository, not a complete copy of upstream source. Build the patch against the pinned upstream commit; keep the upstream license and notices when distributing upstream code.
