# Commercial Truck Breakdown Guide

**US & Canada heavy-duty truck, trailer, reefer, bus roadside repair data by state** - from [Truck Repair Directory](https://truckrepairdirectory.com/).

Truck Repair Directory is a free directory of truck repair shops, mobile mechanics, tire services and heavy-duty towing in the United States and Canada (more than 100,000 listings).
This dataset is its open breakdown guide: what goes wrong with commercial trucks, trailers, reefer units and buses on the road, whether it is usually fixed at the roadside,
what a dash code means, and where to look for help in each state or province. It is a sample and a guide, not the directory itself:
to find every shop near a breakdown, use [truckrepairdirectory.com](https://truckrepairdirectory.com/).

- **Find all shops:** [truckrepairdirectory.com](https://truckrepairdirectory.com/) · [Roadside assistance guide](https://truckrepairdirectory.com/roadside-assistance/) · [Emergency truck help](https://truckrepairdirectory.com/emergency-truck-help/)
- **Run a shop? [List your shop free](https://truckrepairdirectory.com/add-your-business/)** · [Owner login / claim your listing](https://truckrepairdirectory.com/owner/)

> **Data limit:** 816 of the 929 `breakdown_cases` rows are service requests with no recorded outcome, and 820 have no likely cause.
> Only 103 rows have a known outcome (92 fixed at the roadside, 11 towed). Every share in this card shows the count behind it, and no share is shown when fewer than 10 outcomes are known.

> Information only. Not a substitute for a qualified mechanic. In an emergency (fire, smoke, injuries, a vehicle in a traffic lane) call 911.

## Contents

| Config | Rows | What it is |
|---|---:|---|
| [`breakdown_cases`](#breakdown_cases) | 929 | Anonymous road-call records: vehicle type, make/model/year, system, symptom, likely cause, fixed at the roadside or towed, state, highway, month |
| [`fault_codes`](#code-configs) | 189 | J1939 engine fault codes (SPN) in plain English |
| [`abs_codes`](#code-configs) | 841 | Bendix, WABCO and Haldex ABS blink codes for trucks and trailers |
| [`transmission_codes`](#code-configs) | 1,274 | Eaton, Allison, Volvo I-Shift / Mack mDRIVE and Detroit DT12 transmission codes |
| [`reefer_alarms`](#code-configs) | 536 | Thermo King and Carrier Transicold reefer alarm codes |
| [`older_truck_codes`](#code-configs) | 340 | J1587 MID / PID / SID codes for pre-2010 trucks |
| [`bus_and_rv`](#bus_and_rv) | 55 | Bus, coach and RV repair and tire help per state / province |
| [`directory_samples`](#directory_samples) | 258 | Up to 5 sample listings per state / province, each linking to its page on Truck Repair Directory |
| [`truck_stops_rest_areas`](#truck_stops_rest_areas) | 1,686 | Rest areas and public truck parking from public-domain and open government sources |

Organized by category (system), state / province, vehicle type (semi-truck, trailer, reefer trailer, straight truck, bus, RV), make / model and symptom.

## How to use

```python
from datasets import load_dataset

cases = load_dataset("TruckRepairDirectory/commercial-truck-breakdown-guide", "breakdown_cases", split="train")
codes = load_dataset("TruckRepairDirectory/commercial-truck-breakdown-guide", "fault_codes", split="train")

# Air-system calls in Texas and how often they were fixed at the roadside
tx_air = cases.filter(lambda r: r["state"] == "TX" and r["system"] == "air system")
print(len(tx_air), sum(1 for r in tx_air if r["roadside_fixable"]))
```

Try it without code in the free static Space: [TruckRepairDirectory/breakdown-guide](https://huggingface.co/spaces/TruckRepairDirectory/breakdown-guide).

Related: [Truck Breakdown Calls Study 2026](https://huggingface.co/datasets/TruckRepairDirectory/truck-breakdown-calls-study) (also on [Kaggle](https://www.kaggle.com/datasets/truckrepairdirectory/truck-breakdown-calls-study)) · [FindTrucksService](https://findtrucksservice.com/) · [MTS Truck Service](https://mtstruckservice.com/)

## breakdown_cases

Real road calls handled by the dispatch team behind Truck Repair Directory (service requests, dispatch calls and completed jobs, 2025-04 to 2026-12).
Every row was rebuilt from structured fields only:

- `system` and `symptom` come from a fixed vocabulary of 22 neutral sentences. No words from customers, drivers or notes are copied.
- `likely_cause` is filled only when the job record shows what was found or repaired (109 rows).
- `roadside_fixable` is `true` when the job record shows a repair at the roadside, `false` when the vehicle was towed, and empty when the outcome is not recorded (most service requests).
- `outcome`, `state`, `highway` (interstate / US route only) and `month` (YYYY-MM).

Privacy: no names, phone numbers, emails, plates, VINs, unit numbers, company names, street addresses, GPS points, prices or vendor rates.
Any state + system group with fewer than 5 rows is shown by region only (`state` empty, `region` set); region groups still under 5 rows are left out (108 rows).
Every row passed an automated PII scan (phones, emails, VINs, plates, money amounts, street addresses, unit numbers, GPS pairs, and our customer and vendor name lists): **0 hits**.

## Code configs

`fault_codes`, `abs_codes`, `transmission_codes`, `reefer_alarms` and `older_truck_codes` hold the code number, the system it belongs to and **our own plain-English meaning**.
Maker and SAE description text is not included; the `notes` column says what was left out. Each row has a `page_url` to the full page on
truckrepairdirectory.com (older-truck PID / SID pages are on findtrucksservice.com, the same team's sister directory).
The same code number means different things on different systems: always check which ABS, transmission or reefer brand it is.
Maker manuals cited in `reference_documents` belong to their owners.

## bus_and_rv

Per state / province: how many shops say on their own website or name that they repair or tow buses and coaches, the bus makes they name,
the number of bus / RV calls in `breakdown_cases`, and links to the bus repair page and the commercial tire page (bus and RV tires 22.5 in. and larger).
Counts only, no listings. See also [school bus fleets](https://truckrepairdirectory.com/for/school-buses/).

## directory_samples

Up to 5 listings per state / province, chosen from listings that are public on truckrepairdirectory.com and claimed, phone-verified or backed by checked evidence.
Fields: name, city, state, services, mobile service and 24-hour flags (when known), and the listing URL. No phone numbers, emails, street addresses or rates:
open the listing page for contact details. This is a sample; the full directory is only on [truckrepairdirectory.com](https://truckrepairdirectory.com/) and may not be copied in bulk.

## truck_stops_rest_areas

Rest areas and public truck parking whose location was confirmed by at least two independent sources, published only from:
BTS NTAD Truck Stop Parking (FHWA Jason's Law survey, 2019; US public domain; truck spaces labelled "BTS, 2019 survey"),
BC Ministry of Transportation rest areas (Open Government Licence - British Columbia), and Québec Ministère des Transports et de la Mobilité durable "Parc routier" (CC BY 4.0).
Rows that exist only in OpenStreetMap, in TxDOT files or in third-party lists are not included. Find truck stops by highway on [Truck Repair Directory](https://truckrepairdirectory.com/truck-stops/).

## Counts by state and province

State-level counts for `breakdown_cases` (rows shown by region only: US Midwest: 202 · US Northeast: 80 · US South: 202 · US West: 119 · Western Canada: 6).

| State | Breakdown cases | Directory samples | Rest areas | Bus repair shops |
|---|---:|---:|---:|---:|
| [Alabama](https://truckrepairdirectory.com/truck-repair-shop/al/) | 6 | 5 | 25 | 5 |
| [Alaska](https://truckrepairdirectory.com/truck-repair-shop/ak/) | 0 | 1 | 0 | 0 |
| [Arizona](https://truckrepairdirectory.com/truck-repair-shop/az/) | 8 | 5 | 22 | 12 |
| [Arkansas](https://truckrepairdirectory.com/truck-repair-shop/ar/) | 0 | 5 | 20 | 5 |
| [California](https://truckrepairdirectory.com/truck-repair-shop/ca/) | 64 | 5 | 74 | 79 |
| [Colorado](https://truckrepairdirectory.com/truck-repair-shop/co/) | 8 | 5 | 19 | 7 |
| [Connecticut](https://truckrepairdirectory.com/truck-repair-shop/ct/) | 0 | 5 | 18 | 8 |
| [Delaware](https://truckrepairdirectory.com/truck-repair-shop/de/) | 0 | 3 | 1 | 2 |
| [District of Columbia](https://truckrepairdirectory.com/truck-repair-shop/dc/) | 0 | 1 | 0 | 0 |
| [Florida](https://truckrepairdirectory.com/truck-repair-shop/fl/) | 19 | 5 | 64 | 42 |
| [Georgia](https://truckrepairdirectory.com/truck-repair-shop/ga/) | 0 | 5 | 26 | 18 |
| [Hawaii](https://truckrepairdirectory.com/truck-repair-shop/hi/) | 0 | 2 | 0 | 2 |
| [Idaho](https://truckrepairdirectory.com/truck-repair-shop/id/) | 0 | 5 | 10 | 5 |
| [Illinois](https://truckrepairdirectory.com/truck-repair-shop/il/) | 5 | 5 | 62 | 30 |
| [Indiana](https://truckrepairdirectory.com/truck-repair-shop/in/) | 12 | 5 | 37 | 14 |
| [Iowa](https://truckrepairdirectory.com/truck-repair-shop/ia/) | 8 | 5 | 33 | 4 |
| [Kansas](https://truckrepairdirectory.com/truck-repair-shop/ks/) | 0 | 5 | 34 | 3 |
| [Kentucky](https://truckrepairdirectory.com/truck-repair-shop/ky/) | 0 | 5 | 20 | 9 |
| [Louisiana](https://truckrepairdirectory.com/truck-repair-shop/la/) | 7 | 5 | 9 | 13 |
| [Maine](https://truckrepairdirectory.com/truck-repair-shop/me/) | 0 | 3 | 12 | 1 |
| [Maryland](https://truckrepairdirectory.com/truck-repair-shop/md/) | 0 | 5 | 11 | 22 |
| [Massachusetts](https://truckrepairdirectory.com/truck-repair-shop/ma/) | 0 | 5 | 23 | 21 |
| [Michigan](https://truckrepairdirectory.com/truck-repair-shop/mi/) | 6 | 5 | 68 | 15 |
| [Minnesota](https://truckrepairdirectory.com/truck-repair-shop/mn/) | 19 | 5 | 49 | 14 |
| [Mississippi](https://truckrepairdirectory.com/truck-repair-shop/ms/) | 0 | 5 | 20 | 13 |
| [Missouri](https://truckrepairdirectory.com/truck-repair-shop/mo/) | 10 | 5 | 35 | 10 |
| [Montana](https://truckrepairdirectory.com/truck-repair-shop/mt/) | 7 | 1 | 47 | 9 |
| [Nebraska](https://truckrepairdirectory.com/truck-repair-shop/ne/) | 5 | 4 | 17 | 1 |
| [Nevada](https://truckrepairdirectory.com/truck-repair-shop/nv/) | 0 | 5 | 27 | 5 |
| [New Hampshire](https://truckrepairdirectory.com/truck-repair-shop/nh/) | 0 | 5 | 10 | 6 |
| [New Jersey](https://truckrepairdirectory.com/truck-repair-shop/nj/) | 7 | 5 | 17 | 25 |
| [New Mexico](https://truckrepairdirectory.com/truck-repair-shop/nm/) | 10 | 5 | 26 | 3 |
| [New York](https://truckrepairdirectory.com/truck-repair-shop/ny/) | 23 | 4 | 70 | 38 |
| [North Carolina](https://truckrepairdirectory.com/truck-repair-shop/nc/) | 0 | 5 | 47 | 23 |
| [North Dakota](https://truckrepairdirectory.com/truck-repair-shop/nd/) | 0 | 4 | 16 | 4 |
| [Ohio](https://truckrepairdirectory.com/truck-repair-shop/oh/) | 7 | 5 | 85 | 32 |
| [Oklahoma](https://truckrepairdirectory.com/truck-repair-shop/ok/) | 7 | 5 | 22 | 12 |
| [Oregon](https://truckrepairdirectory.com/truck-repair-shop/or/) | 0 | 5 | 35 | 3 |
| [Pennsylvania](https://truckrepairdirectory.com/truck-repair-shop/pa/) | 0 | 5 | 63 | 16 |
| [Rhode Island](https://truckrepairdirectory.com/truck-repair-shop/ri/) | 0 | 5 | 2 | 2 |
| [South Carolina](https://truckrepairdirectory.com/truck-repair-shop/sc/) | 7 | 5 | 25 | 5 |
| [South Dakota](https://truckrepairdirectory.com/truck-repair-shop/sd/) | 0 | 5 | 21 | 4 |
| [Tennessee](https://truckrepairdirectory.com/truck-repair-shop/tn/) | 0 | 5 | 33 | 10 |
| [Texas](https://truckrepairdirectory.com/truck-repair-shop/tx/) | 57 | 5 | 9 | 90 |
| [Utah](https://truckrepairdirectory.com/truck-repair-shop/ut/) | 0 | 4 | 23 | 3 |
| [Vermont](https://truckrepairdirectory.com/truck-repair-shop/vt/) | 0 | 5 | 15 | 1 |
| [Virginia](https://truckrepairdirectory.com/truck-repair-shop/va/) | 6 | 5 | 32 | 20 |
| [Washington](https://truckrepairdirectory.com/truck-repair-shop/wa/) | 5 | 4 | 37 | 9 |
| [West Virginia](https://truckrepairdirectory.com/truck-repair-shop/wv/) | 0 | 3 | 20 | 2 |
| [Wisconsin](https://truckrepairdirectory.com/truck-repair-shop/wi/) | 7 | 4 | 25 | 7 |
| [Wyoming](https://truckrepairdirectory.com/truck-repair-shop/wy/) | 0 | 5 | 12 | 2 |

| Province / territory | Breakdown cases | Directory samples | Rest areas | Bus repair shops |
|---|---:|---:|---:|---:|
| [Alberta](https://truckrepairdirectory.com/truck-repair-shop/ab/) | 0 | 5 | 0 | 27 |
| [British Columbia](https://truckrepairdirectory.com/truck-repair-shop/bc/) | 0 | 5 | 125 | 6 |
| [Manitoba](https://truckrepairdirectory.com/truck-repair-shop/mb/) | 0 | 4 | 0 | 2 |
| [New Brunswick](https://truckrepairdirectory.com/truck-repair-shop/nb/) | 0 | 1 | 0 | 0 |
| [Nova Scotia](https://truckrepairdirectory.com/truck-repair-shop/ns/) | 0 | 3 | 0 | 0 |
| [Ontario](https://truckrepairdirectory.com/truck-repair-shop/on/) | 0 | 5 | 0 | 33 |
| [Quebec](https://truckrepairdirectory.com/truck-repair-shop/qc/) | 0 | 2 | 133 | 0 |
| [Saskatchewan](https://truckrepairdirectory.com/truck-repair-shop/sk/) | 0 | 5 | 0 | 2 |

## Help by service

Real counts from `breakdown_cases` (929 calls). A call can count under more than one service. "Known outcome" = recorded as fixed at the roadside or towed.

| Service | Calls in our data | Repaired at the roadside | Recorded outcomes | Where to get help |
|---|---:|---|---|---|
| Towing and recovery | 18 | fixed at the roadside in 0 of 1 calls with a known outcome (under 10 known outcomes, no share shown) | towed to a shop: 1, winched out / recovered: 1 | [Heavy-duty towing - Truck Repair Directory](https://truckrepairdirectory.com/heavy-duty-towing/) · [Semi towing - FindTrucksService](https://findtrucksservice.com/semi-towing/) |
| Tires | 249 | fixed at the roadside in 33 of 34 calls with a known outcome (97%) | tire repaired or replaced at the roadside: 30, repaired at the roadside: 2, parts installed at the roadside: 1, towed to a shop: 1, inspected on site: 1 | [Truck tire service - Truck Repair Directory](https://truckrepairdirectory.com/tire-repair-shop/) · [Truck tire service - FindTrucksService](https://findtrucksservice.com/truck-tire-service/) |
| Trailer repair | 179 | fixed at the roadside in 21 of 23 calls with a known outcome (91%) | repaired at the roadside: 9, tire repaired or replaced at the roadside: 9, parts installed at the roadside: 3, inspected on site: 2, winched out / recovered: 2, towed to a shop: 2 | [Semi-trailer repair - Truck Repair Directory](https://truckrepairdirectory.com/semi-trailer-repair/) · [Trailer repair - FindTrucksService](https://findtrucksservice.com/trailer-repair/) |
| Reefer repair | 64 | fixed at the roadside in 2 of 2 calls with a known outcome (under 10 known outcomes, no share shown) | repaired at the roadside: 2, inspected on site: 1 | [Reefer trailer repair - Truck Repair Directory](https://truckrepairdirectory.com/reefer-trailer-repair/) · [Reefer repair - FindTrucksService](https://findtrucksservice.com/reefer-repair/) · [Reefer alarm codes - Truck Repair Directory](https://truckrepairdirectory.com/reefer-codes/) |
| Diagnostics, engine and DEF | 228 | fixed at the roadside in 27 of 31 calls with a known outcome (87%) | repaired at the roadside: 23, parts installed at the roadside: 4, inspected on site: 4, towed to a shop: 4 | [Diesel engine repair - Truck Repair Directory](https://truckrepairdirectory.com/diesel-engine-repair/) · [Fault codes - Truck Repair Directory](https://truckrepairdirectory.com/fault-codes/) · [Truck diagnostics - FindTrucksService](https://findtrucksservice.com/truck-diagnostics/) · [Low power and fuel diagnosis - 123truckrepair.com](https://123truckrepair.com/low-power-and-fuel-diagnosis/) |
| Mobile / roadside repair | 929 | fixed at the roadside in 92 of 103 calls with a known outcome (89%) | repaired at the roadside: 49, tire repaired or replaced at the roadside: 30, parts installed at the roadside: 13, towed to a shop: 11, inspected on site: 8, winched out / recovered: 2 | [Mobile truck repair - Truck Repair Directory](https://truckrepairdirectory.com/mobile-truck-repair/) · [Roadside assistance - Truck Repair Directory](https://truckrepairdirectory.com/roadside-assistance/) |

What is counted: towing and recovery = system "towing and recovery"; tires = system "tires"; trailer repair = problem on a trailer or system "trailer body and coupling";
reefer repair = system "reefer unit" or a reefer trailer; diagnostics, engine and DEF = systems engine, DEF / DPF / aftertreatment, electrical and cooling; mobile / roadside repair = all calls.

## Tools on our sites

- Engine fault codes: [Truck Repair Directory](https://truckrepairdirectory.com/fault-codes/) · [FindTrucksService diagnostics](https://findtrucksservice.com/truck-diagnostics/) · [123truckrepair.com fault code guide](https://123truckrepair.com/fault-codes-guide/)
- ABS blink codes: [Truck Repair Directory](https://truckrepairdirectory.com/abs-codes/) · [123truckrepair.com air brake and ABS guide](https://123truckrepair.com/air-brake-and-abs-diagnostics/)
- Reefer alarms: [Truck Repair Directory](https://truckrepairdirectory.com/reefer-codes/) · [FindTrucksService](https://findtrucksservice.com/reefer-codes/)
- Truck stops and rest areas: [Truck Repair Directory](https://truckrepairdirectory.com/truck-stops/) · Pre-trip checklist: [Truck Repair Directory](https://truckrepairdirectory.com/tools/pre-trip-checklist/) · Trip check: [FindTrucksService](https://findtrucksservice.com/trip-check/)
- Repair cost estimator: [mtstruckservice.com](https://mtstruckservice.com/cost-estimator) · Breakdown data: [road calls](https://truckrepairdirectory.com/calls/) · [truck repair deserts report](https://truckrepairdirectory.com/reports/truck-repair-deserts/) · [mtstruckservice.com breakdown data](https://mtstruckservice.com/truck-breakdown-data/)
- Repair guides: [FindTrucksService guides](https://findtrucksservice.com/guides/) · Free shop finder and API for your website: [widget](https://truckrepairdirectory.com/tools/) · [API](https://truckrepairdirectory.com/developers/)

## Use in Claude / ChatGPT

Add one of these MCP server URLs as a custom connector:

- **Truck Repair Directory app** - search real listed shops, towing, tire and mobile repair by place: `https://truckrepairdirectory.com/mcp` (find_truck_service, get_listing, breakdown_help, lookup_place, list_services, how_to_list_your_shop)
- **MTS Truck Repair**: `https://findtrucksservice.com/mcp` (shops, truck stops, breakdown plan, fault / ABS / transmission / older-truck / reefer codes, dash lights, pre-trip checklist)
- **MTS Mobile Truck Repair Service** (dispatch): `https://mtstruckservice.com/mcp` (truck help, services, locations, recent jobs, truck stops, code lookups, carrier lookup, pre-trip checklist)

## Breakdown guides on Truck Repair Directory

[Mobile truck repair](https://truckrepairdirectory.com/mobile-truck-repair/) · [Truck repair shops](https://truckrepairdirectory.com/truck-repair-shop/) · [Heavy-duty towing](https://truckrepairdirectory.com/heavy-duty-towing/) ·
[Tire service](https://truckrepairdirectory.com/tire-repair-shop/) · [Diesel engine repair](https://truckrepairdirectory.com/diesel-engine-repair/) · [Trailer repair](https://truckrepairdirectory.com/semi-trailer-repair/) ·
[Reefer repair](https://truckrepairdirectory.com/reefer-trailer-repair/) · [Transmission](https://truckrepairdirectory.com/transmission-shop/) · [Air brakes](https://truckrepairdirectory.com/air-brake-service/) ·
[Fault codes](https://truckrepairdirectory.com/fault-codes/) · [ABS codes](https://truckrepairdirectory.com/abs-codes/) · [Transmission codes](https://truckrepairdirectory.com/transmission-codes/) · [Reefer alarms](https://truckrepairdirectory.com/reefer-codes/) ·
[Older truck codes](https://truckrepairdirectory.com/j1587-codes/) · [Dash lights](https://truckrepairdirectory.com/dash-lights/) · [Pre-trip checklist](https://truckrepairdirectory.com/tools/pre-trip-checklist/) · [Highway corridors](https://truckrepairdirectory.com/corridors/)

## Sources and licences

| Config | Source | Licence |
|---|---|---|
| breakdown_cases | Truck Repair Directory dispatch records (anonymized) | CC BY 4.0 |
| fault_codes, abs_codes, transmission_codes, reefer_alarms, older_truck_codes | Truck Repair Directory code kit, our own wording; maker documents cited for reference only | CC BY 4.0 (our wording) |
| bus_and_rv | Truck Repair Directory / FindTrucksService shop data (counts only) | CC BY 4.0 |
| directory_samples | Truck Repair Directory public listings (sample) | CC BY 4.0; bulk copying of the directory is not permitted |
| truck_stops_rest_areas | BTS NTAD (US public domain); DataBC MOT rest areas (OGL-BC); Données Québec Parc routier (CC BY 4.0) | as listed, attribution kept per row |

Attribution: **Truck Repair Directory, truckrepairdirectory.com**. Contains information licensed under the Open Government Licence - British Columbia.
Québec data: Ministère des Transports et de la Mobilité durable du Québec, CC BY 4.0.


## Limitations

- Most `breakdown_cases` rows are service requests; their repair outcome is not recorded. Calls cluster in the months shown and in states with more traffic, so counts are not a market measure.
- Code meanings are short plain-English summaries. Confirm with the maker's service information or a qualified technician before repairs.
- Listings, hours and services change. Call the shop to confirm before you go.

## Citation

```bibtex
@misc{truckrepairdirectory_breakdown_guide_2026,
  title        = {Commercial Truck Breakdown Guide (US and Canada)},
  author       = {Truck Repair Directory},
  year         = {2026},
  howpublished = {\url{https://huggingface.co/datasets/TruckRepairDirectory/commercial-truck-breakdown-guide}},
  note         = {truckrepairdirectory.com}
}
```

<sub>Operated by MTS Mobile Truck Repair Service LLC.</sub>
