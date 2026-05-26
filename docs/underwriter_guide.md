# BiomassBond Underwriter Guide
**v2.3.1** — last updated May 2026 (Renata please double-check the versioning before the Stavanger demo)

---

## Overview

This guide is for underwriters using the BiomassBond real-time exposure dashboard. If you're reading this because something broke, go directly to [Claim Audit Trails](#claim-audit-trails). If you're onboarding, start here and read everything. Yes, everything. I know it's long.

BiomassBond pulls sensor telemetry from cage-mounted dissolved oxygen probes, acoustic biomass estimators, and feed conversion monitors. We run this through our mortality prediction models and surface the output as exposure signals that update every 15 minutes (configurable per policy, see §3.2).

Quick note: the system is *not* a replacement for your judgment. It's a tool. A very loud, very insistent tool that will ping you at 3am if DO levels drop below 6.2 mg/L. You have been warned.

---

## 1. Dashboard Basics

Log in at `app.biomassbond.io/underwriter`. SSO is configured for most orgs but if yours isn't working, ping ops (not me, I'm not ops, I'm just the person who wrote this doc).

The main dashboard has three panels:

- **Active Exposure Map** — geographic view of all live policies with risk overlays
- **Signal Feed** — real-time telemetry events sorted by severity
- **Portfolio Summary** — aggregate exposure across your book, refreshes every 5 min

The map uses color coding:

| Color | Meaning |
|-------|---------|
| Green | Normal operating range, no elevated signals |
| Yellow | One or more soft-threshold breaches, monitoring elevated |
| Orange | Hard threshold breach or 2+ correlated signals — intervention recommended |
| Red | Mortality event likely in progress or confirmed |
| Grey | Sensor offline / no telemetry for >2 hours |

Grey is bad in a different way than Red. Grey means you're flying blind. Always investigate grey before red, because red at least means the system knows something.

---

## 2. Real-Time Exposure Dashboard

### 2.1 What you're actually looking at

Each cage unit on the map has a **Risk Score** between 0 and 1000. This is not a probability. I know everyone asks. It is a composite score derived from:

- Dissolved oxygen trend (weighted 0.34)
- Temperature variance vs. seasonal baseline (0.21)
- Biomass density index (0.19)
- Feed conversion anomaly (0.14)
- Historical site mortality coefficient (0.12)

Weights were calibrated against 2023–2025 Norwegian and Chilean loss data. There's an internal note somewhere about recalibrating for Mediterranean sea bass operations but honestly that work is still blocked — see JIRA-8827 if you have access.

### 2.2 Thresholds and alerts

Default alert thresholds are set at policy inception. You can override them per-policy in the Settings tab under `Risk Parameters > Alert Thresholds`. Changes take effect on the next telemetry cycle.

**Do not lower thresholds to suppress alerts.** I'm adding this note because it happened. You know who you are.

Hard thresholds (system-generated, cannot be suppressed):

- Risk Score ≥ 750: automatic internal incident flag
- Risk Score ≥ 900: underwriter notification + claims pre-authorization queue

### 2.3 Dynamic Premium Signals

Okay this is the part that people ask about most. The premium signal is a suggested premium adjustment index, ranging from -15% to +40% of base premium. It updates nightly (00:30 UTC) based on rolling 7-day telemetry.

The signal shows up in the policy sidebar as **Δ Premium Indicator**. It is advisory only. You still have to actually adjust the premium through the normal endorsement workflow in the policy management system. The dashboard doesn't write to the PMS directly — this was a deliberate decision and yes there are tickets open to change it but for now, manual step. Copy the value, go to PMS, create endorsement. Sorry.

Interpretation guide:

- **-15% to 0%**: Site is performing well, below-average loss profile. You can consider a credit on renewal.
- **0% to +15%**: Baseline. Nothing interesting happening.
- **+15% to +30%**: Elevated risk trend. Review telemetry, consider conditional endorsement or inspection requirement.
- **+30% to +40%**: Serious. Talk to the insured. Consider suspending new capacity additions.
- **> +40% cap**: System won't go above 40 but if you're here the cage is probably already orange or red.

There's a known issue where the signal sometimes shows NaN for new policies in the first 72 hours. This is expected, not a bug, the model needs baseline data. Well, it's technically a bug but Dmitri says it's "by design" so. Log it anyway with the policy number if you see it.

---

## 3. Policy Configuration

### 3.1 Coverage Parameters

Each policy has:

- **Maximum Liable Biomass (MLB)** — in tonnes, agreed at inception
- **Trigger Threshold** — the Risk Score level at which coverage conditions activate
- **Observation Window** — how long elevated signals must persist before a claim is valid (minimum 4 hours, default 12)
- **Sensor Redundancy Requirement** — how many independent sensor streams must agree (minimum 2)

The redundancy requirement exists because single-sensor failures happen constantly. Don't let an insured file a claim on one bad probe reading. The system won't let it through but you'll still get the support ticket.

### 3.2 Telemetry Refresh Rates

Default: 15 minutes
Premium tier: 5 minutes
Enterprise/large-tonnage: 1 minute (requires dedicated data pipeline, talk to Karim)

If a client is asking for sub-1-minute refresh, the answer is no. The sensor hardware doesn't support it and the one time we said yes to the Bodø operation it created a mess that took three weeks to clean up. There's a note in the sales playbook about this now.

### 3.3 Sensor Vendor Compatibility

We currently support: Aquamonitrix, OxyGuard, AquaWATCH, FishTalk Bio, and the Vaki RS sensors. The AKVA Group integration is in beta — do not include AKVA-only sites in any policies rated above tier 2 until the integration is out of beta. CR-2291 tracks this.

---

## 4. Claim Audit Trails

This is the important one. Every event that contributes to a claim is logged immutably. You cannot delete entries. (I know you can't, I'm saying this for the insureds who ask.)

### 4.1 Accessing the Audit Trail

Policy page → **Claims** tab → select claim → **View Full Audit Trail**

The trail shows:

- Timestamped telemetry readings (raw values, not processed)
- Risk Score history for the observation window
- Alert triggers with exact threshold values at time of trigger
- Any manual overrides or threshold changes made during the claim period (flagged in red)
- Sensor online/offline events

The last point matters: if a sensor went offline and came back during a mortality event, that's logged. If an insured swapped probe firmware during the observation window, that's logged. If someone accessed the portal during the event, that's logged. No surprises.

### 4.2 Claim Validation Workflow

1. Pre-authorization triggers at Risk Score ≥ 900 (automatic)
2. Claims team is notified and begins preliminary review
3. Underwriter receives notification with link to audit trail snapshot
4. 48-hour window for underwriter review (this window is contractual, don't miss it)
5. Approve, deny, or request additional evidence
6. If approved, payment authorization goes to finance

For catastrophic events (MLB > 200 tonnes or multi-cage simultaneous event), escalation to senior underwriter is required before step 5. This is not optional. #441 was opened after someone skipped this.

### 4.3 Red Flags in Audit Trails

Things to look for that may indicate a questionable claim:

- Sensor offline events immediately before a spike in Risk Score
- Manual threshold changes in the 24 hours before a claim trigger
- Feed conversion anomalies that don't correlate with the biomass density signal (can indicate misreported stocking)
- Site access logs showing insured portal activity during the overnight hours of an event (not disqualifying but note it)
- Multiple claims from the same site in a 90-day window

I'll be honest — the last one should probably be automated and it's on the roadmap. For now it's a manual check. Add it to your review checklist.

---

## 5. Known Issues and Workarounds

*Last updated by me at 2am before the April release, some of this may be stale*

| Issue | Workaround |
|-------|-----------|
| NaN in premium signal for new policies (<72h) | Wait. It resolves. Log the policy ID anyway. |
| Audit trail PDF export times out for events >30 days | Export in 2-week chunks. Yes this is annoying. |
| Map doesn't load on Safari 16 | Use Chrome. I'm sorry. Frontend knows. |
| AKVA sensor data shows 2-hour lag | Known, CR-2291, do not use for live claims decisions |
| Risk Score shows 0 for archived policies | Expected behavior but looks alarming. Won't fix. |
| Session timeout during claim review loses form state | Save draft every few minutes. Or we fix it in v2.4, whichever comes first. |

---

## 6. API Access for Underwriters

If you're the type who wants to pull data programmatically (hello, you know who you are), we have a read-only API for underwriters. Docs at `api.biomassbond.io/docs`.

Your token is generated from `Settings > API Access > Generate Token`. Tokens expire every 90 days. The system will email you a reminder at 7 days out and again at 1 day out. If you miss both emails that's on you.

<!-- TODO: add rate limit documentation before this goes public — Renata asked about this at the last sync, she's right, we should have it here -->

Base URL: `https://api.biomassbond.io/v2`

Key endpoints you'll actually use:

- `GET /policies/{id}/risk-score` — current risk score + 7-day history
- `GET /policies/{id}/audit-trail` — full event log (paginated)
- `GET /portfolio/exposure-summary` — aggregate view, same as dashboard
- `GET /signals/premium-delta` — current premium signal for all active policies

Everything returns JSON. Timestamps are UTC, ISO 8601. Biomass values are in tonnes. Don't ask me to change the units, that conversation happened already and the answer is no.

---

## 7. Escalation Contacts

Please do not use these for general questions. That's what the Slack channel is for.

- **System outage / data missing**: ops-oncall@biomassbond.io (PagerDuty rotated, someone will respond)
- **Sensor vendor integration issues**: Karim, he knows
- **Claims escalation (MLB >200t or multi-cage)**: senior underwriting team, they're in the shared calendar
- **Billing / policy admin**: not my department, check the internal directory

For everything else: `#underwriting-support` in Slack. Response time is not guaranteed after 6pm CET but someone usually checks.

---

*Ce document n'est pas parfait — si vous trouvez une erreur, dites-le moi ou corrigez-le vous-même, j'accepte les PR.*

*Последнее: пожалуйста, не изменяйте пороговые значения без разговора со мной сначала. Просто не надо.*