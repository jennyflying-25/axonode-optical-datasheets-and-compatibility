# Axonode Optical Transceiver Datasheets & OEM Compatibility Matrix (EN / ES)

Public, read-only engineering repository hosting **standard optical transceiver PDF datasheets (1G–400G, Single-Fiber BiDi, CWDM, Access Switches)**, **anonymized field evaluation proof**, and **open-source OEM compatibility CSV tables** for ISPs, WISPs, regional electric utilities, and system integrators.

Maintained by the pre-shipment validation desk at **[Axonode](https://www.axonode.net/?utm_source=github&utm_medium=readme&utm_campaign=en_202612_datasheets&utm_content=repo_header)** (US / EU) and **[Axonode Solution](https://axonodesolution.com/?utm_source=github&utm_medium=readme&utm_campaign=es_202612_datasheets&utm_content=repo_header_es)** (LATAM — Español).

> **Pre-Shipment Validation Standard**: Every in-stock optical transceiver is individually EEPROM-coded, verified on real switch hardware (Cisco, Arista, Juniper, MikroTik, Huawei, Ubiquiti, ZTE, HPE/Aruba), and checked for DOM/DDM telemetry and connector cleanliness before **3–5 business day international air dispatch**. Need to validate fit before a full rollout? Ask about **2 test samples** or send your BOM for a **1-business-day engineering compatibility review**.

---

## 1. Open-Source OEM Compatibility CSVs (`/compatibility`)

Download or parse directly via raw GitHub links for BOM audits, spare-parts planning, and multi-vendor switch deployments:

| CSV File | Records | Coverage | Direct Raw Link |
| :--- | :---: | :--- | :--- |
| [`top-oem-cross-reference-en-es.csv`](compatibility/top-oem-cross-reference-en-es.csv) | 26 Families | **Multi-Vendor Flagship Cross-Reference** (Cisco, Arista, Juniper, MikroTik, Huawei, Ubiquiti, HPE, ZTE) mapped to Axonode P/Ns, temperature grades & PDF datasheets | [Raw CSV](https://raw.githubusercontent.com/jennyflying-25/axonode-optical-datasheets-and-compatibility/main/compatibility/top-oem-cross-reference-en-es.csv) |
| [`cisco-catalyst-9300-series-transceiver-matrix.csv`](compatibility/cisco-catalyst-9300-series-transceiver-matrix.csv) | 1,664 Rows | **Cisco Catalyst 9300 / 9300L / 9300LM / 9300X** transceiver compatibility matrix (min IOS XE release, DOM support, reach, media & temp) | [Raw CSV](https://raw.githubusercontent.com/jennyflying-25/axonode-optical-datasheets-and-compatibility/main/compatibility/cisco-catalyst-9300-series-transceiver-matrix.csv) |
| [`cisco-catalyst-9300-uplink-modules.csv`](compatibility/cisco-catalyst-9300-uplink-modules.csv) | 502 Rows | **Cisco Catalyst 9300 / 9300X Network Modules** (`C9300-NM-*`, `C9300X-NM-*`) mapped to supported OEM transceiver PIDs | [Raw CSV](https://raw.githubusercontent.com/jennyflying-25/axonode-optical-datasheets-and-compatibility/main/compatibility/cisco-catalyst-9300-uplink-modules.csv) |

---

## 2. Temperature-Grade Policy (Engineering Reference)

| Speed Tier | Commercial Temp (`0–70°C`) | Industrial Temp (`-40°C to +85°C`) | Typical Deployment |
| :--- | :---: | :---: | :--- |
| **1G / 10G / 25G** (`SFP` / `SFP+` / `SFP28`) | Yes | **Yes** | Indoor POPs (C-Temp) or outdoor WISP towers & unconditioned cabinets (I-Temp) |
| **40G / 100G** (`QSFP+` / `QSFP28`) | **Yes** | Consult engineering desk | Aggregation, metro rings, and core uplinks |
| **400G** (`QSFP-DD ER4 / DR4`) | **Yes (0–70°C ONLY)** | Not offered | Conditioned POPs, regional utility core rings, and data centers |

See full thermal selection guide: [Commercial (0–70°C) vs Industrial (-40°C to +85°C) Optical Transceivers](https://www.axonode.net/posts/industrial-vs-commercial-temperature-optical-transceivers?utm_source=github&utm_medium=readme&utm_campaign=en_202612_datasheets&utm_content=temp_guide).

---

## 3. Official Overviews, Selection Guides & Field Proof (`/guides`)

| Document | Scope | PDF View / Download |
| :--- | :--- | :--- |
| **2026 One-Page Product Overview** | 1G–800G transceivers, BiDi/WDM, DAC/AOC, passives & edge | [View PDF](guides/Axonode-One-Page-Catalog-2026.pdf) · [Direct Download](https://raw.githubusercontent.com/jennyflying-25/axonode-optical-datasheets-and-compatibility/main/guides/Axonode-One-Page-Catalog-2026.pdf) |
| **A4 Optical Path & Validation Flyer (V3)** | End-to-end fiber link architecture & 4-step QA path | [View PDF](guides/Axonode-A4-Product-Flyer-V3.pdf) · [Direct Download](https://raw.githubusercontent.com/jennyflying-25/axonode-optical-datasheets-and-compatibility/main/guides/Axonode-A4-Product-Flyer-V3.pdf) |
| **ISP & Data-Center Spares Shortlist** | 20 high-frequency 10G–100G spares with Axonode P/Ns | [View PDF](guides/Axonode-ISP-Spares-Recommendation.pdf) · [Direct Download](https://raw.githubusercontent.com/jennyflying-25/axonode-optical-datasheets-and-compatibility/main/guides/Axonode-ISP-Spares-Recommendation.pdf) |
| **Duplex vs BiDi vs CWDM/DWDM Guide** | Fiber-constrained ISP decision framework & reach limits | [View PDF](guides/Axonode-BiDi-vs-Duplex-WDM-Selection-Guide.pdf) · [Direct Download](https://raw.githubusercontent.com/jennyflying-25/axonode-optical-datasheets-and-compatibility/main/guides/Axonode-BiDi-vs-Duplex-WDM-Selection-Guide.pdf) |
| **Cisco & Juniper Quick Cross-Reference** | 1-page printable OEM-to-Axonode cross-reference chart | [View PDF](guides/Axonode-Cisco-Juniper-Cross-Reference.pdf) · [Direct Download](https://raw.githubusercontent.com/jennyflying-25/axonode-optical-datasheets-and-compatibility/main/guides/Axonode-Cisco-Juniper-Cross-Reference.pdf) |
| **400G ER4 Arista 7280R3 Field Evaluation** | Anonymized 39.9 km span CLI, RS-FEC & DOM report (0–70°C) | [View PDF](guides/Axonode-400G-ER4-Arista-Field-Evaluation-Anonymized.pdf) · [Direct Download](https://raw.githubusercontent.com/jennyflying-25/axonode-optical-datasheets-and-compatibility/main/guides/Axonode-400G-ER4-Arista-Field-Evaluation-Anonymized.pdf) |

---

## 4. Standard Product Datasheets (`/datasheets`)

### 4.1 1G & 10G SFP / SFP+ Transceivers (`datasheets/1g-10g/`)
| Model / P/N | Specification | Temp Grade | Datasheet PDF |
| :--- | :--- | :---: | :--- |
| `SFP-MM8524-S5xx` | 1G 1000BASE-SX, 850nm MMF, 550m, Duplex LC | `0–70°C` / `-40~+85°C` | [PDF](datasheets/1g-10g/SFP-1G-SX-850nm-550m-SFP-MM8524-S5xx.pdf) |
| `SFP-SM3124-10xx` | 1G 1000BASE-LX, 1310nm SMF, 10km, Duplex LC | `0–70°C` / `-40~+85°C` | [PDF](datasheets/1g-10g/SFP-1G-LX-1310nm-10km-SFP-SM3124-10xx.pdf) |
| `SFP-GEx-Txx` | 1G 1000BASE-T Copper RJ-45, 100m | `0–70°C` / `-40~+85°C` | [PDF](datasheets/1g-10g/SFP-1G-T-Copper-RJ45-SFP-GEx-Txx-B.pdf) |
| `SFP-MM85TG-S3Dx` | 10G 10GBASE-SR, 850nm MMF, 300m, Duplex LC | `0–70°C` / `-40~+85°C` | [PDF](datasheets/1g-10g/SFP-10G-SR-850nm-300m-SFP-MM85TG-S3Dx.pdf) |
| `SFP-SM31TG-10Dx` | 10G 10GBASE-LR, 1310nm SMF, 10km, Duplex LC | `0–70°C` / `-40~+85°C` | [PDF](datasheets/1g-10g/SFP-10G-LR-1310nm-10km-SFP-SM31TG-10Dx.pdf) |
| `SFP-SM31TG-40Dx` | 10G 10GBASE-ER, 1310nm SMF, 40km, Duplex LC | `0–70°C` / `-40~+85°C` | [PDF](datasheets/1g-10g/SFP-10G-ER-1310nm-40km-SFP-SM31TG-40Dx.pdf) |
| `SFP-SM55TG-80DI` | 10G 10GBASE-ZR, 1550nm SMF, 80km, Industrial | `-40~+85°C` | [PDF](datasheets/1g-10g/SFP-10G-ZR-1550nm-80km-I-Temp-SFP-SM55TG-80DI.pdf) |

### 4.2 Single-Fiber BiDi & CWDM (`datasheets/bidi-wdm/` — EN / LATAM ES)
| Model / P/N | Specification (Wavelengths & Reach) | Temp Grade | Datasheet PDF |
| :--- | :--- | :---: | :--- |
| `SFP-BS3524-20Dx` | 1G SFP BiDi 20km — **TX 1310nm / RX 1550nm** (Side A) | `0–70°C` / `-40~+85°C` | [PDF](datasheets/bidi-wdm/SFP-1G-BiDi-20km-1310T-1550R-SFP-BS3524-20Dx.pdf) |
| `SFP-BS5324-20Dx` | 1G SFP BiDi 20km — **TX 1550nm / RX 1310nm** (Side B) | `0–70°C` / `-40~+85°C` | [PDF](datasheets/bidi-wdm/SFP-1G-BiDi-20km-1550T-1310R-SFP-BS5324-20Dx.pdf) |
| `SFP-BL23TG-10Dx` | 10G SFP+ BiDi 10km — **TX 1270nm / RX 1330nm** (Upstream) | `0–70°C` / `-40~+85°C` | [PDF](datasheets/bidi-wdm/SFP-10G-BiDi-10km-1270T-1330R-SFP-BL23TG-10Dx.pdf) |
| `SFP-BL32TG-10Dx` | 10G SFP+ BiDi 10km — **TX 1330nm / RX 1270nm** (Downstream) | `0–70°C` / `-40~+85°C` | [PDF](datasheets/bidi-wdm/SFP-10G-BiDi-10km-1330T-1270R-SFP-BL32TG-10Dx.pdf) |
| `SFP-BL45TG-40Dx` | 10G SFP+ BiDi 40km — **TX 1490nm / RX 1550nm** (Side A) | `0–70°C` / `-40~+85°C` | [PDF](datasheets/bidi-wdm/SFP-10G-BiDi-40km-1490T-1550R-SFP-BL45TG-40Dx.pdf) |
| `SFP-BL54TG-40Dx` | 10G SFP+ BiDi 40km — **TX 1550nm / RX 1490nm** (Side B) | `0–70°C` / `-40~+85°C` | [PDF](datasheets/bidi-wdm/SFP-10G-BiDi-40km-1550T-1490R-SFP-BL54TG-40Dx.pdf) |
| `SFP-CDxxTG-40Dx` | 10G SFP+ CWDM 40km — **1270–1390nm** Duplex LC | `0–70°C` / `-40~+85°C` | [PDF](datasheets/bidi-wdm/SFP-10G-CWDM-40km-SFP-CDxxTG-40Dx.pdf) |
| `SFP-BL23T5-20DC` | 25G SFP28 BiDi 20km — **TX 1270nm / RX 1330nm** (Side A) | `0–70°C` | [PDF](datasheets/bidi-wdm/SFP28-25G-BiDi-20km-1270T-1330R-SFP-BL23T5-20DC.pdf) |
| `SFP-BL32T5-20DC` | 25G SFP28 BiDi 20km — **TX 1330nm / RX 1270nm** (Side B) | `0–70°C` | [PDF](datasheets/bidi-wdm/SFP28-25G-BiDi-20km-1330T-1270R-SFP-BL32T5-20DC.pdf) |
| `QFP-BPxxHG-40DC` | 100G QSFP28 BiDi ER1 40km — **1305 / 1309nm PAM4** | `0–70°C` | [PDF](datasheets/bidi-wdm/QSFP28-100G-BiDi-40km-QFP-BPxxHG-40DC.pdf) |

### 4.3 25G / 40G / 100G / 400G High-Speed Optics (`datasheets/25g-40g-100g-400g/`)
| Model / P/N | Specification | Temp Grade | Datasheet PDF |
| :--- | :--- | :---: | :--- |
| `SFP-MM85T5-S3DI` | 25G SFP28 25GBASE-SR, 850nm MMF, Industrial | `-40~+85°C` | [PDF](datasheets/25g-40g-100g-400g/SFP28-25G-SR-850nm-I-Temp-SFP-MM85T5-S3DI.pdf) |
| `SFP-SM31T5-10DI` | 25G SFP28 25GBASE-LR, 1310nm SMF 10km, Industrial | `-40~+85°C` | [PDF](datasheets/25g-40g-100g-400g/SFP28-25G-LR-1310nm-10km-I-Temp-SFP-SM31T5-10DI.pdf) |
| `QFP-SM31FG-10DC` | 40G QSFP+ 40GBASE-LR4, 1310nm SMF, 10km, LC | `0–70°C` | [PDF](datasheets/25g-40g-100g-400g/QSFP-40G-LR4-1310nm-10km-QFP-SM31FG-10DC.pdf) |
| `QFP-MM85HG-S1DC` | 100G QSFP28 100GBASE-SR4, 850nm MMF, 100m, MPO-12 | `0–70°C` | [PDF](datasheets/25g-40g-100g-400g/QSFP28-100G-SR4-850nm-100m-QFP-MM85HG-S1DC.pdf) |
| `QFP-LW31HG-10DC` | 100G QSFP28 100GBASE-LR4, LAN-WDM, 10km, LC | `0–70°C` | [PDF](datasheets/25g-40g-100g-400g/QSFP28-100G-LR4-10km-QFP-LW31HG-10DC.pdf) |
| `QFP-LW31HG-40DC` | 100G QSFP28 100GBASE-ER4, LAN-WDM, 40km, LC | `0–70°C` | [PDF](datasheets/25g-40g-100g-400g/QSFP28-100G-ER4-40km-QFP-LW31HG-40DC.pdf) |
| `QFP-SM31QG-DR4C` | 400G QSFP-DD 400GBASE-DR4, 500m, MPO-12 APC | **`0–70°C` (Commercial)** | [PDF](datasheets/25g-40g-100g-400g/QSFP-DD-400G-DR4-500m-0-70C-QFP-SM31QG-DR4C.pdf) |
| `QDD-LW31QG-ER4C` | 400G QSFP-DD 400GBASE-ER4, 40km, Duplex LC | **`0–70°C` (Commercial)** | [PDF](datasheets/25g-40g-100g-400g/QSFP-DD-400G-ER4-40km-0-70C-QDD-LW31QG-ER4C.pdf) |

### 4.4 Fiber-Uplink Access Switches (`datasheets/switches/`)
| Model | Description | Temp Grade | Datasheet PDF |
| :--- | :--- | :---: | :--- |
| `MVE-S688GP-2F` | 8-Port Gigabit L2+ Managed PoE Switch + 2x SFP Uplinks | `-20~+55°C` | [PDF](datasheets/switches/Axonode-MVE-S688GP-2F-8Port-L2-Managed-PoE-Switch-2xSFP.pdf) |
| `IE08G2E` | 8-Port Gigabit Unmanaged Switch + 2x SFP Uplinks | `-10~+50°C` | [PDF](datasheets/switches/Axonode-IE08G2E-8Port-Gigabit-Unmanaged-Switch-2xSFP.pdf) |

---

## 5. Related Engineering Resources & BOM Support

- **English (US / EU — `axonode.net`)**:
  - [Pre-Shipment Switch Compatibility & Validation Proof](https://www.axonode.net/posts/switch-compatibility-pre-shipment-validation-test-proof?utm_source=github&utm_medium=readme&utm_campaign=en_202612_datasheets&utm_content=footer_qa)
  - [400GBASE-ER4 QSFP-DD 40km Product Specs (0–70°C)](https://www.axonode.net/products/400gbase-er4-qsfp-dd-40km-optical-transceiver?utm_source=github&utm_medium=readme&utm_campaign=en_202612_datasheets&utm_content=footer_400g)
  - [Submit BOM / Request 2 Test Samples](https://www.axonode.net/contact-us?utm_source=github&utm_medium=readme&utm_campaign=en_202612_datasheets&utm_content=footer_cta)
- **Español (LATAM — `axonodesolution.com`)**:
  - [Guía BiDi Monofibra (1G–100G) y Conversor 40G→10G QSA para ISP](https://axonodesolution.com/posts/modulos-bidi-1g-100g-conversor-40g-10g-isp-latinoamerica?utm_source=github&utm_medium=readme&utm_campaign=es_202612_datasheets&utm_content=footer_bidi_es)
  - [Par Emparejado SFP 1G BiDi 20km](https://axonodesolution.com/products/1g-bidi-sfp-20km-par-emparejado-1310nm-1550nm-fibra-unica?utm_source=github&utm_medium=readme&utm_campaign=es_202612_datasheets&utm_content=footer_1gbidi_es)
  - [Adaptador Conversor 40G QSFP+ a 10G SFP+ (QSA)](https://axonodesolution.com/products/40g-qsfp-plus-to-10g-sfp-plus-converter-qsa-adapter-a-fg-tg-sx-cvr?utm_source=github&utm_medium=readme&utm_campaign=es_202612_datasheets&utm_content=footer_qsa_es)
  - [Solicitar Revisión de Compatibilidad o Cotización BOM](https://axonodesolution.com/contact-us?utm_source=github&utm_medium=readme&utm_campaign=es_202612_datasheets&utm_content=footer_cta_es)
- **Companion Open-Source Repositories**:
  - [Optical Transceiver Field Troubleshooting Checklists (EN/ES)](https://github.com/jennyflying-25/optical-transceiver-field-checklists)
  - [Guía Fibra Óptica BiDi y QSA para ISPs en LATAM (ES)](https://github.com/jennyflying-25/guia-fibra-optica-bidi-qsa-isp-latam)

## License
MIT License — free for network engineers, ISPs, and integrators to reference, download, and integrate into BOM audits.
