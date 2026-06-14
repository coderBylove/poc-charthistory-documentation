# Development Rules

## Mirroring Rule (CRITICAL)
- **Source of Truth:** The FREE version (`algotrader_v5.1_free`) is ALWAYS the source of truth for UI components and core shared logic.
- **Workflow:** You MUST always edit the FREE version first. Then, those identical changes should be mirrored to the PAID version (`algotrader_v5.1_paid`).
- **ChartArea.vue:** `ChartArea.vue` in the FREE version is the absolute source of truth. The PAID version's `ChartArea.vue` يجب always be an exact mirror or properly synchronized with it.
