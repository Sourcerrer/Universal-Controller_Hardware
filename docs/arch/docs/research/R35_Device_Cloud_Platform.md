# R35 — Device cloud platform: provisioning, OTA and royalty (plan)

Status: PLAN — owner decisions of 2026-11-27 recorded; nothing built yet. Requirements are not changed here: the
PRD rows (cloud, provisioning, OTA) are added when the owner confirms this plan.
Date: 2026-11-27
Scope: every board we ship or design: Universal Controller modules (Fieldbus controller, 4G modem card, Wi-Fi + BLE,
LoRa, Tier-2 router), the Access Controller, and boards designed for clients on a royalty basis.

## 1. Summary

- **Owner decisions (2026-11-27):**
  - One Firebase project for all boards: the Access Controller's existing project (`access-controller-60c4a`), so there is one console and one client ledger.
  - A new, planned device platform beside the Access Controller endpoints, not an extension of them, plus a free staging project.
  - **Firmware updates included for the support term:** no per-update credits.
  - The Access Controller client portal is finished first; platform work starts after it.
- **Why not stretch the Access Controller backend:** it identifies devices by Wi-Fi MAC, models one board type, charges
  per update and has seven cloud URLs compiled into the firmware. The PRD needs per-module identity keys, a module
  family with stacks, firmware plus hardware royalties, signed and rollback-protected updates on four different update
  mechanisms, and CRA support (section 3).
- **The platform in five parts:**
  1. One stable, versioned device API on our own domain.
  2. Factory registration plus client claim instead of typing keys into devices.
  3. Signed-manifest OTA, verified on the device.
  4. One data model for all hardware.
  5. Shared ₹ billing with the Access Controller.

## 2. Owner statements and how they were read (2026-11-27)

| Owner statement | Interpretation used here |
|---|---|
| "we are also designing hardware for clients now on royalty basis . also there will be many more board other than current access controller. can this same firebase console be used. or should we start another more planned project with OTA updates simplified" / "as well as provisioining" | One platform for all boards, with simpler OTA and provisioning. Offered: same project with a new platform, a new Firebase project, or extending the current backend. Owner chose **same project, new platform**. |
| OTA billing question (CRA: security updates free during the support period) | Owner chose **updates included for the support term**. |
| "just create the plan in universal controller arch docs" | This report. The PRD is not edited until the plan is confirmed. |
| "for now concentrate on finising the access controller" | Platform work waits until the Access Controller client portal is done. |

## 3. What exists today, and the gaps

The Access Controller backend lives in the `AC_Tools` repo (sibling of the Access Controller firmware repo since
2026-11-27): Cloud Functions (Node 22), Firestore, Cloud Storage for firmware images, and an admin console on
Firebase Hosting.

**Reusable as is:**
- **Clients:** client records with a ₹ balance and a history (ledger).
- **Royalty slabs per application:** `billing.js` already prices "₹2,000 for the first 20 devices, then a lower rate", as PRD §4.16.
- **Admin:** admin users and authentication, and the admin console.

| Area | Access Controller backend today | Platform need (PRD) |
|---|---|---|
| Identity | Wi-Fi MAC, trusted as given; client ID + provisioning key typed on the device | Unique identity key per module from manufacture in protected storage (SEC-3, SEC-5); serial linked to identity (MFG-3) |
| Product model | One board type; "products" are firmware apps | A module family with hardware revisions and MCU cards (BASE-11), stacks with a coordinator (SYS-5), boards designed for clients |
| Royalty | Per app per device, by slab | Firmware royalty per module type (₹2,000 for the first 20, then the module's rate) plus ₹500 hardware royalty on every Fieldbus controller (§4.16) |
| OTA | Per-update credits, request/approval flow, update terms; ESP-IDF only | Secure boot and signed, rollback-protected updates everywhere (SEC-2): MCUboot (BASE-6), ESP32-C6 own slots (WB-7), LoRaWAN FUOTA (LORA-7), RAUC / OpenWrt on the router (FW-2); SBOM per release and ≥ 5-year support (SEC-9); security updates free (CRA Annex I Part II (8)) |
| Device API | Seven function URLs compiled into firmware, on two hostnames. On 2026-11-27 a client network that blocked `*.a.run.app` stopped a board from provisioning | One stable, versioned address |
| Operations | One project, no staging; one 2,700-line functions file | Staging and production; code split by area |

## 4. Plan

### 4.1 Stable device API

- **One base URL** on our own domain, e.g. `https://api.<domain>/v1/…`: a Firebase Hosting rewrite to one Cloud Function in `us-central1`. Firmware stores only the base URL, so the backend can move without reflashing.
- **Versioned paths.** An old version keeps running while devices still use it.
- **Authentication:**
  - **TLS:** it ends in the coordinator (SEC-8).
  - **Device identity:** mutual TLS where the MCU can hold a client certificate; otherwise requests signed with the device key.
- **Endpoints (draft):**
  - `POST /v1/register`: factory registration.
  - `POST /v1/checkin`: the device sends its identity, model, hardware revision, each module's firmware version and health; the reply carries its binding, config version and any update offer.
  - `POST /v1/report`: update results.
  - Firmware images come through short-lived download links.

### 4.2 Identity and provisioning: factory registration + client claim

1. **Factory** (common USB-C test jig, MFG-2):
   - Each module generates its key pair in protected storage: TrustZone / PSA on the STM32H5 and C5, the digital-signature peripheral on the ESP32-C6.
   - The jig reads the serial, model, hardware revision, unique ID and public key, and registers the unit as `manufactured`.
   - Optionally, the cloud signs a device certificate from our own CA.
2. **Claim:**
   - **Admin:** assigns units to a client by order or batch.
   - **Client:** or claims them in the client portal by serial, QR label or CSV.
   - **Royalty:** charged at claim: the firmware royalty per module type by slab, plus the hardware royalty where it applies. The unit becomes `active`.
3. **First connection:** the unit, or its coordinator for a stack, checks in with its identity and receives its binding and configuration. Nobody types keys on a device; on-board pages only set up the network.

- **Stacks:** the coordinator reports its peer-authenticated member modules (SEC-5). Each module is its own unit, with its own serial, royalty and firmware.
- **Transfers and returns:** the admin moves a unit between clients, and the move is recorded in the history.

### 4.3 OTA, simplified

- **Releases:**
  - **Scope:** one firmware product per target (module type + MCU card + hardware revision range).
  - **Contents:** version, image hash, size, signature, minimum bootloader, SBOM, release notes, channel (stable / beta) and a security flag.
- **Signing at release, with offline keys:**
  - MCUboot for the STM32 Zephyr modules (Fieldbus controller, LoRa).
  - ESP-IDF secure boot v2 for the ESP32-C6 and the Access Controller.
  - RAUC or sysupgrade signing for the router.
  - Devices verify the signatures, so the cloud only distributes images and decides who gets what.
- **Rollout:** a target version per channel and per client or group, staged by percentage, with pause and rollback. Each device reports its result.
- **Entitlement:** updates are included for the support term (owner, 2026-11-27). There are no update credits, and security updates are always free.
- **Delivery per module:**

  | Module | Path |
  |---|---|
  | Fieldbus controller | Into its NOR MCUboot slot (BASE-6) |
  | Wi-Fi + BLE | Into its own ESP32-C6 slots (WB-7) |
  | LoRa | Its own OTA by LoRaWAN FUOTA (LORA-7); the cloud hands the image to the network server's FUOTA service |
  | Router | RAUC / sysupgrade |
- **Cost control:** a check-in reads one cached manifest per target (≤ 2 Firestore reads), never a scan of devices.
- **hawkBit:** SEC-10 names "Eclipse hawkBit or similar". This plan keeps update management in Firebase (free tier, one console); a hawkBit-compatible flow can be added later if wanted.

### 4.4 Data model (new Firestore collections beside the Access Controller ones)

| Collection | Holds |
|---|---|
| `hardware_models` | Module types and boards, with revisions; owner (us or a client); hardware royalty terms |
| `firmware_products` | Firmware per target, with `releases` and SBOMs |
| `units` | One per physical module: serial, identity, model and revision, status, client, firmware versions |
| `stacks` | Coordinator plus member units |
| `rollouts` | Target version per channel, client or group, and progress |
| `clients` (shared) | ₹ balance and ledger, shared with the Access Controller; new ledger types for firmware and hardware royalties |

### 4.5 Billing

- **One client account:** a shared ₹ balance and history with the Access Controller.
- **Royalties, charged at claim:**
  - **Firmware royalty:** per module type by slab (§4.16).
  - **Hardware royalty:** ₹500 on every Fieldbus controller.
  - **Client-designed boards:** carry their own hardware royalty terms.
- **Boards show device counts only, never ₹**, as on the Access Controller today.

### 4.6 Consoles

- **Admin console:** extended with hardware models, releases and rollouts, units and claims.
- **Client portal:** the one being built now for the Access Controller in `AC_Tools` becomes the platform's client portal. It already covers bulk provisioning, devices, balance, history, a connection self-test and USB provisioning.

### 4.7 The Access Controller on the platform

- **What it becomes:** one hardware model (Waveshare ESP32-S3-ETH-8DI-8RO) with its firmware apps.
- **Boards in the field:** keep today's endpoints, unchanged, until they update. New Access Controller firmware moves to `/v1`.
- **Identity:** existing boards keep MAC identity, since they have no key in protected storage. New boards can get a device key when they are flashed.

### 4.8 Environments and cost

- **Projects:** production is the existing project (Blaze plan, used within its no-cost quotas); staging is a new free project.
- **No-cost limits to design for:** Firestore 50,000 reads and 20,000 writes per day, Cloud Functions 2 million invocations per month, and Hosting and Storage within their free limits.
- **Guard:** a ₹ budget alert in Google Cloud Billing.

## 5. Phases

1. **Access Controller client portal** (now, in `AC_Tools`): no platform change.
2. **Foundations:** the staging project, the `/v1` API on our domain, the data model, and factory registration from the production flasher and test jig.
3. **Claim and royalty** in the client portal; new Access Controller firmware on `/v1`.
4. **OTA:** manifests and rollouts, the signing pipeline per family (ESP-IDF, MCUboot), and an SBOM per release.
5. **Universal Controller modules:**
   - Fieldbus controller: MCUboot, with TF-M identity on the H5.
   - Wi-Fi + BLE.
   - Router: RAUC / OpenWrt.
   - LoRa: FUOTA through a LoRaWAN network server.

## 6. Open questions for the owner

| # | Question |
|---|---|
| 1 | Domain for the device API. |
| 2 | Device certificates: signed by our own CA in the cloud, or per batch at the factory? |
| 3 | Support term per product (SEC-9 asks ≥ 5 years for the Universal Controller; Access Controller?). |
| 4 | When royalty is charged for client-designed boards: at claim, at manufacture (batch report), or both. |
| 5 | LoRaWAN network server for FUOTA (ChirpStack self-hosted, or a hosted service). |
| 6 | Keep update management in Firebase as planned, or still run hawkBit (SEC-10)? |
| 7 | Moving existing Access Controller data into the new collections, and when. |
