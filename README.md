# Agent-WIN

> Agent AI cho **OTC** — TheHumanTeam

## Mục tiêu

Tăng trưởng kinh doanh

## Skills có sẵn

| Skill | Dùng khi |
|-------|---------|
| `brainstorming` | Design features trước khi build |
| `multi-agent-brainstorming` | Cho features phức tạp/rủi ro cao |
| `spec-writer` | Viết spec theo chuẩn SDD |
| `kpi-dashboard-design` | Thiết kế dashboard theo dõi KPI |

## Cấu trúc vault

```
vaults/
├── vault-1-core/      ← Đọc trước: mục tiêu, glossary, rules
├── vault-2-live/      ← Trạng thái hiện tại + data được sync
├── vault-3-standards/ ← SOPs, playbooks
└── vault-4-strategy/  ← Roadmap
```

## Data được sync ra `shared/`

| File | Sync đến | Ghi chú |
|------|---------|---------|
| `vault-2-live/data/weekly-report.md` | `shared/Agent-WIN/weekly-report.md` | Hàng ngày 00:00 |
| `vault-2-live/data/customer-data.md` | `shared/Agent-WIN/customer-data.md` | Hàng ngày 00:00 |

## Liên kết

- [Humaner-Agent](https://github.com/your-org/Humaner-Agent) — Hub trung tâm
- [squad-chapter-operations-guide](https://github.com/your-org/TheHumanTeam/blob/main/squad-chapter-operations-guide.md)
