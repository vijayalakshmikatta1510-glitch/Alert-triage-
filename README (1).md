# Alert Triage Workflow — Cloud Security Dashboard

An interactive, single-file HTML prototype of a Security Operations Center (SOC) alert triage workflow, built as a Product Management case study.

## Overview

Cloud security teams are overwhelmed by alert volume — analysts often handle 100+ alerts per shift, the majority of which are false positives. This prototype explores a triage workflow designed to reduce that fatigue by surfacing the right context automatically, instead of requiring analysts to manually cross-reference multiple tools.

The design is grounded in patterns from leading SIEM and cloud security products (Splunk Enterprise Security, Microsoft Sentinel, Datadog Cloud SIEM, Palo Alto Cortex XSIAM).

## Screens

**1. Alert Inbox** — A prioritized, filterable queue of open alerts with severity badges, stat cards, search, and bulk actions (assign, close as false positive).

**2. Investigation Detail** — The core screen. Surfaces entity context, a baseline-anomaly indicator ("is this normal for this user/resource?"), a chronological event timeline, and correlated related alerts — answering the analyst's most time-consuming question without leaving the page.

**3. Resolution & Action** — A standardized decision form (false positive / escalate / remediate / monitor) with conditional remediation steps and a live audit trail preview, built for compliance and consistency across analysts.

## Tech

Vanilla HTML, CSS, and JavaScript. No build step, no dependencies beyond a CDN-hosted icon font. Supports light and dark mode automatically based on system preference.

## Run it

Open `alert_triage_dashboard.html` directly in any browser.

## Why this exists

Built to demonstrate product thinking — problem framing, competitive research, and prioritization — translated into a working interactive prototype rather than a static mockup, as part of a Product Management internship assignment.
