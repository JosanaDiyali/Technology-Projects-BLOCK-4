
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
TikTok has several environmental impacts because it depends on large data centres and global digital networks. Data centres store and process billions of videos, recommendations, comments and user interactions. They require significant electricity to power servers and cooling systems. If this energy comes from fossil fuels, it increases greenhouse gas emissions and contributes to climate change. Data centres also use water for cooling, which may place pressure on local water supplies, particularly in dry regions. Manufacturing servers, smartphones and network equipment requires metals, energy and other raw materials. Replacing this equipment creates electronic waste, which can pollute land and water if it is not recycled properly. TikTok’s continuous video streaming also transfers large amounts of data through mobile networks, Wi-Fi systems and internet infrastructure, consuming additional electricity. Users can reduce their impact by lowering video quality, limiting screen time, keeping devices longer and using Wi-Fi efficiently, while TikTok can use renewable energy and efficient technology.
## 2) Case A — Data‑centre operator: <Amazon Web Services (AWS)>

### 2.1 What they report (energy, carbon by scope, water)
AWS is part of Amazon, which publishes annual sustainability reports covering its environmental performance. The following figures are from the 2024 reporting year.

Scope 1 emissions: Amazon reported approximately 15.13 million metric tonnes of CO₂ equivalent (MtCO₂e) from direct operations, including fuel combustion and refrigerant emissions. [1]

Scope 2 emissions: Emissions from purchased electricity were approximately 2.80 MtCO₂e using the market-based method. [1]

Scope 3 emissions: Amazon reported approximately 50.32 MtCO₂e from indirect value-chain activities, including suppliers, transportation and other indirect sources. [1]

Renewable electricity: Amazon reported that 100% of its electricity consumption was matched with renewable energy in 2024. This is an annual matching claim and does not mean that every data centre used renewable electricity at every hour. [2]

Power Usage Effectiveness (PUE): AWS reported a global PUE of 1.15 in 2024. This indicates relatively efficient data-centre infrastructure because less additional energy is required for cooling and other supporting systems. [2]

Water Usage Effectiveness (WUE): Amazon reported a global data-centre WUE of 0.15 litres per kWh of IT energy in 2024, representing a 17% improvement compared with 2023. [3]

Water replenishment: Amazon reported returning 4.3 billion litres of water to communities through active replenishment projects in 2024. AWS also has a target to become water positive by 2030. [3]
- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)

### 2.2 LB vs MB in practice (2–4 sentences)
Location-based (LB) emissions calculate electricity-related emissions using the average carbon intensity of the electricity grid in the location where the data centre operates. Market-based (MB) emissions use contractual arrangements, such as renewable electricity certificates and power purchase agreements, to calculate emissions.

LB is particularly important for engineering decisions because it shows the environmental impact of using electricity in a particular region and at a particular time. For example, running a computing workload on a grid that relies heavily on coal can create more emissions than running the same workload on a grid with substantial renewable electricity.

AWS provides a Customer Carbon Footprint Tool (CCFT), which includes both LB and MB emissions. Since June 2025, customers have been able to view location-based emissions alongside market-based figures, helping them understand the carbon intensity of the electricity grids supporting their cloud services. [4]
### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
AWS must balance data-centre location, electricity availability, network performance and environmental impact. Building facilities close to users can reduce latency and improve service reliability, but the nearest region may not have the cleanest electricity supply. Choosing a region with lower-carbon electricity can reduce location-based emissions, although it may increase network distance and latency. The International Energy Agency (IEA) highlights the growing electricity demand from data centres and the importance of locating facilities where electricity supply and grid capacity are available. [5]

Water is another important consideration because data centres require cooling to prevent servers from overheating. Evaporative cooling can reduce electricity consumption but uses water, which can create pressure on local supplies, particularly during hot and dry periods. Air-based and some direct-liquid cooling systems can reduce water requirements, although they have different energy and infrastructure demands. Peak-day water consumption is also important because cooling demand can increase during heatwaves, even when annual water-use figures appear relatively low. Therefore, AWS should consider local water availability, cooling technology and seasonal demand when selecting data-centre locations.
---

## 3) Case B — Digital platform: <tiktok>

### 3.1 What’s public (policies, metrics)
TikTok is a major video-sharing platform that relies on data centres, internet networks and digital infrastructure to provide its services. Its environmental impact comes from storing videos, processing recommendations, supporting user interactions and delivering content to millions of users.

TikTok does not publish a complete, publicly accessible global breakdown of its platform's total electricity consumption and greenhouse gas emissions in the sources reviewed. However, its UK subsidiary, TikTok Information Technologies UK Limited, publishes environmental information in its annual company accounts.

The company's 2025 UK reporting provides the following figures:

Scope 1 emissions: 29.13 tonnes of CO₂ equivalent (tCO₂e), mainly from refrigerants and fire-extinguisher systems. [7]

Scope 2 location-based emissions: 1,014.44 tCO₂e from purchased electricity. [7]

Scope 2 market-based emissions: 726.02 tCO₂e, reflecting the company's electricity purchasing arrangements. [7]

Scope 3 emissions: 17,695.53 tCO₂e from business travel. [7]

Total location-based emissions: 18,739.10 tCO₂e across the reported scopes. [7]

TikTok's reporting also identifies renewable electricity use at its Ireland data centre. Its 2024 UK reporting stated that the use of verified renewable electricity at this facility helped reduce market-based Scope 2 emissions. [8]

However, these figures relate to the UK subsidiary and should not be interpreted as TikTok's total global environmental footprint. They also do not provide a complete measurement of the electricity consumed by all data centres and networks supporting TikTok worldwide.

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
