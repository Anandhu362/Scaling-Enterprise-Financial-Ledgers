# 🚀 Architecture Migration: Scaling Enterprise Financial Ledgers

**Status:** Completed | **Focus:** High-Availability, Immutable Ledgers, Event-Driven Architecture

Most developers patch production bugs. We execute complete architectural shifts. This document outlines the migration of our enterprise cash management system from a synchronous, single-database model to a highly scalable **Event-Driven Outbox Architecture**.

## ⚠️ The Bottleneck

Production financial systems do not care about quick fixes; they care about whether the immutable ledger is actually scalable. We identified critical bottlenecks threatening system integrity:

* **BigQuery DML Quota Limits:** Concurrent writes were crashing due to rate limits on insert operations.
* **State Desynchronization:** UI dashboards were desyncing from the live backend during heavy load.
* **Zero-Balance Deployment Risks:** The risk of live vault balances dropping to zero during a live deployment cutover.

Instead of adding basic retry loops and hoping for the best, we stopped patching and started restructuring.

<p align="center">
  <img src="./docs/assets/bq-quota-error.png" alt="BigQuery DML Quota Error Logs" width="850">
  <br>
  <em>Fig 1: Production logs showing BigQuery DML insert operation rate limit failures.</em>
</p>

---

## 🏗️ The Architectural Shift

We made the system bulletproof by completely separating our **transactional database** from our **analytical database**. 

By utilizing an Outbox microservice, we eliminated synchronous database locks completely. Our new architecture relies on three core pillars:

1.  **Real-Time Firestore Database Locks:** Ensuring zero-trust, atomic transactions on the live state.
2.  **Event-Driven Outbox Pattern:** Safely queuing payload data without blocking the UI.
3.  **Microservice Worker:** An asynchronous Cloud Function handling the heavy BigQuery analytics streaming.

<p align="center">
  <img src="./docs/assets/architecture-diagram.png" alt="Event-Driven Outbox Architecture Diagram" width="850">
  <br>
  <em>Fig 2: The decoupled data flow from Client UI -> Firestore Outbox -> BigQuery Ledger.</em>
</p>

### The Implementation

The core of this shift relies on an atomic batch operation. We update the live vault state for the frontend (sub-100ms) while simultaneously pushing the immutable ledger payload into the Outbox collection. 

<p align="center">
  <img src="./docs/assets/atomic-batch-snippet.png" alt="Firestore Atomic Batch Code Snippet" width="700">
  <br>
  <em>Fig 3: The atomic batch execution guaranteeing state consistency.</em>
</p>

---

## 🚢 Safe Deployment Strategy: State Hydration

To safely deploy this massive data shift without triggering panic on the operational floor, we executed a "State Hydration" protocol.

We didn't just push code. Before flipping the switch on the production branch, we:
1. Ran a secure hydration script to pull live, consolidated BigQuery totals.
2. Injected those exact totals into the new Firestore structural schema.
3. Deployed the frontend to instantly connect to the newly populated live state.

<p align="center">
  <img src="./docs/assets/production-dashboard.jpg" alt="Live Production Dashboard" width="850">
  <br>
  <em>Fig 4: The fully synced production dashboard operating on the new architecture.</em>
</p>

---

## 📊 Results & Impact

* ✅ **Zero Downtime:** Operations continued seamlessly during the cutover.
* ✅ **Zero Data Loss:** Complete historical ledger preservation.
* ✅ **Perfectly Synced Vaults:** Real-time UI updates with zero database locking conflicts.

**The takeaway:** Less patching. More engineering. Solid architecture prevents panic.
