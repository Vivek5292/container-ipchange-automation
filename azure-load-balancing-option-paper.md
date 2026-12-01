# Azure Load Balancing — Option Paper

**Prepared for:** Chief of Staff (on behalf of the principal)
**Prepared by:** Brock, Azure Cloud Architect
**Date:** 2 December 2026
**Revision:** 3 — Model A private anycast corrected against Azure Route Server and Virtual WAN BGP capabilities (community pattern verified; Virtual WAN variant qualified)
**Status:** Decision-ready draft — research only, no Azure resources were changed
**Scope:** Five load-balancing scenarios across Australia East (Sydney) and Australia Southeast (Melbourne), each under two exposure models

---

## Executive summary

**One recommended path per scenario, under each exposure model**

| # | Scenario | Model A — private-only | Model B — public internet |
|---|---|---|---|
| 1 | Multi-region Sydney + Melbourne | **Regional App Gateway v2 private-only + Azure Private DNS failover**; **or a BGP anycast /32 over Azure Route Server + NVA** where sub-TTL failover is mandatory (A5) | **Front Door Premium → App Gateway v2 WAF in each region**, active-active with priority failover |
| 2 | Single region, multiple zones | **Zone-redundant private App Gateway v2 (HTTP) or internal Standard LB (TCP/UDP)**, Australia East only | **Zone-redundant WAF_v2 App Gateway (HTTP) or Standard LB (TCP/UDP)** with public frontend, Australia East only |
| 3 | Azure only | **Private App Gateway + Private Link + Private DNS + internal LB**; **or ARS anycast + NVA**; APIM internal as a regional alternative | **Front Door Premium + App Gateway v2 + Standard LB + NAT Gateway**, Traffic Manager as cost fallback |
| 4 | Azure + F5 | **Private App Gateway → BIG-IP VE internal VIP** (or F5 internal VIP as edge + internal Azure LB) | **Front Door → App Gateway WAF → BIG-IP VE proxy mode**, F5 for advanced L7 |
| 5 | F5 only | **BIG-IP VE internal VIP pair + private DNS + BIG-IP DNS GSLB with private monitors** | **F5 Distributed Cloud anycast** or BIG-IP VE public VIP + GSLB |

**The decisions the principal must make (three are new)**

1. **Private-only or public?** This is now the first branch, not a detail. It decides whether Front Door, Traffic Manager, and global Load Balancer are candidates at all — in Model A they are disqualified, not merely suboptimal.
2. **Is the workload HTTP/HTTPS, or arbitrary TCP/UDP?** L7 (App Gateway, Front Door) versus L4 (internal Standard LB, global LB). This still picks the product family inside each model.
3. **Must Melbourne actively serve production traffic?** Australia Southeast has **no availability zones** (Microsoft region list, checked 2 Dec 2026). In Model A this is worse: private failover is DNS/automation-bound unless the ARS/NVA anycast pattern is built, so a Melbourne active-active design has no native anycast safety net.
4. **Who owns private DNS, and is split-horizon required?** Private-only designs live or die on zone design, VNet links, and on-prem forwarding. Name choice also leaks intent: a public DNS record or a public CA certificate reveals the service exists.
5. **Must F5 remain in the estate?** If yes, decide whether it is the edge or an inner layer, and whether it is allowed a public IP in Model B at all.
6. **How fast must private failover be, and who operates the anycast NVA?** DNS failover is TTL-bound and costs no new data plane. The ARS/NVA anycast option removes the TTL but adds a self-managed BGP-speaking reverse proxy, health-to-withdrawal automation, and an on-prem steering decision. If the team cannot own that, the honest answer is DNS failover with a documented RTO.

**Most important findings**

- The "single region, multiple availability zones" requirement can only be met in **Australia East**. Australia Southeast is a paired region with **N/A availability zones**.
- **Front Door cannot serve a private-only service.** Premium Private Link makes the *origin* private; the Front Door endpoint and its DNS name remain public. There is no private Front Door mode.
- Azure has **no first-party managed private global L4 or private global anycast product**. Private anycast is still achievable with a BGP-capable NVA advertising a /32 through **Azure Route Server with branch-to-branch**; Virtual WAN hub BGP does **not** carry that /32 to on-premises (documented 2025 limitation). Treat it as a self-managed pattern, not a product.

---

## How to read this paper

- Figures marked **verified** come from the linked Microsoft Learn or F5 page, checked 2 December 2026.
- Figures marked **indicative** are planning estimates, not quotes. No prices are asserted; cost is described by billing shape only.
- Anything marked **unverified** could not be confirmed from a primary source and must be checked before commitment.
- Each scenario has: requirements and assumptions → options table → one Mermaid diagram per option → lens review → limitations (workaround vs vendor-provided) → recommendation and the conditions that would change it. Two F5 variants (S4-A-A5, S5-A-A4) reuse the S1-A-A5 diagram rather than repeating it.
- **Revision 3 correction:** revision 2 said "no private global anycast" without qualification. That was too strong. The accurate statement is: **no first-party managed private anycast product**, but private anycast is achievable with Azure Route Server (branch-to-branch) plus a BGP-capable NVA. Virtual WAN hub BGP does not carry a more-specific /32 to on-premises. Evidence tiers are labelled in the sources section.

### Shared assumptions (not supplied by the principal — validate)

| # | Assumption | Impact if wrong |
|---|---|---|
| A1 | The application is primarily HTTP/HTTPS with public internet users | If it is MQTT, custom TCP, or UDP, global Load Balancer replaces Front Door as the entry layer |
| A2 | Users are predominantly in Australia, with some international | Changes the Front Door vs Traffic Manager economics, not the shortlist |
| A3 | Session state can be externalised (Redis/Cache) or is stateless | Sticky sessions constrain load-balancing choices and failover behaviour |
| A4 | No hard data-sovereignty rule beyond "stays in Australia" | If data must not leave AU even transiently, Front Door caching and F5 Distributed Cloud TLS termination need review |
| A5 | Existing hub-and-spoke landing zone with central Azure Firewall/DDoS plan | Greenfield changes the network diagrams, not the option logic |
| A6 | One subscription can hold the required quota | Otherwise split by region/subscription and raise quotas first |
| A7 | The application can run active-active (shared or replicated data tier) | If not, Scenario 1 collapses to active-passive and the recommendation changes |

---

# Exposure models — definitions and hard rules

## Model A — private / internal only

**Definition.** No public ingress at all: no public IP on the balancing layer, no public DNS name for the service, no internet-reachable hostname. Clients are corporate network users, ExpressRoute/VPN-connected sites, peered VNets, or private-endpoint consumers.

**Acceptance test (all must be true):**

1. Every load-balancing frontend has only a private IP.
2. The service name resolves only from private DNS zones (or on-prem DNS), never from public DNS.
3. No public CA certificate carrying the service name is issued (Certificate Transparency logs publish it).
4. Internet clients cannot connect to any frontend, even unauthenticated.
5. Management access is separate from data-plane access.

If any one fails, the design is Model B with access controls, not Model A.

## Model B — public internet

**Definition.** Public entry is intended. The balancing layer has a public frontend, a public DNS name, and internet clients are expected. Access control (WAF, auth, geo/IP rules) reduces risk but does not change the exposure model.

## Is Front Door ever acceptable for a private-only service?

**No — not as the entry point.** The precise position:

| What Front Door Premium with Private Link origins does | What it does not do |
|---|---|
| Makes the **origin** private: Front Door connects to App Gateway, an internal load balancer, App Service, Storage, API Management, or Container Apps through a private endpoint | It does not make the **Front Door endpoint** private. The `*.azurefd.net` hostname is public and resolvable by anyone |
| Keeps origin traffic on the Microsoft backbone after the edge | It does not remove the public DNS record for a custom domain; custom-domain validation requires a public CNAME (or TXT) record |
| Adds edge WAF, bot rules, DDoS absorption, TLS termination, and optional client mTLS | It does not stop an internet client from reaching the edge and receiving a response (401/403 is still a reachable service) |
| Hides the origin IP/hostname and blocks direct-to-origin attacks | It does not hide the service **name** — the public CNAME and certificate make it discoverable |

**Verdict:** Front Door is disqualified for Model A. The common counter-argument — "the origin is private, so the service is private" — confuses origin protection with entry privacy. If the requirement is "internal users only", the entry itself must be private.

**When it is acceptable:** if "private" actually means "authenticated public" (Entra ID or mTLS at the edge, WAF, no anonymous access), Front Door is a strong choice. That is a Model B design with strong access control, and it should be labelled as such.

## The private global entry gap — and the anycast workaround

**Precise statement (corrected in revision 3).** Azure offers **no first-party managed private global L4 load balancer and no first-party private global anycast product**. The managed global products are public by construction:

| Product | Why it cannot be Model A |
|---|---|
| Azure Front Door | Public anycast endpoint and public DNS name; Private Link only privatises origins *(verified)* |
| Traffic Manager | Public DNS service; Azure endpoints require a PublicIPAddress with a DNS name; health probes originate from the internet. No private endpoint type *(verified endpoint types)* |
| Global Load Balancer (cross-region) | Frontend is **public only**; an internal frontend is explicitly not supported; an ILB cannot be in the backend pool *(verified)* |

**However, private anycast is achievable as a self-managed pattern.** A BGP-capable NVA in each region (HAProxy + ExaBGP, or a vendor NVA such as F5 BIG-IP) originates the same /32 loopback and advertises it to **Azure Route Server with branch-to-branch route exchange enabled**. Route Server propagates the /32 to the ExpressRoute or VPN gateway, and on-premises clients reach one private anycast IP; withdrawing the advertisement moves traffic without waiting for a DNS TTL. *(Community reference: `adstuart/azure-routeserver-anycast`, last commit 20 Oct 2022, explicitly labelled "proof of value/function only".)*

**This is not a Microsoft product, and three caveats decide whether it is production-grade:**

| Caveat | Evidence | Consequence |
|---|---|---|
| **On-prem steering is not automatic.** Route Server preserves AS-path inside Azure, but when ExpressRoute advertises the prefix to on-premises it removes private ASNs; on-premises receives the prefix with AS **12076** | Azure Route Server FAQ *(first-party, checked 2 Dec 2026)* | AS-path prepend in the secondary region does not reach the customer edge. On-prem must steer by local preference/BGP community per circuit, or accept ECMP across both regions. "Nearest region" is not free. |
| **Virtual WAN is not a substitute for on-prem anycast.** Routes from an NVA that are *more specific than the VNet address space* are not propagated to on-premises through the virtual hub | "Scenario: BGP peering with a virtual hub", page updated 26 Mar 2025 *(first-party)* | A /32 anycast prefix advertised by a VWAN-connected NVA will not reach on-prem clients. The `azure-vwan-anycast` repo (last commit 26 Sep 2022) predates this documented limitation. |
| **Health is decoupled from the advertisement unless you build it.** The repos' own future-work list says the BGP announcement should be linked to backend reachability | Both repos, "Future enhancement / work" *(community)* | A healthy NVA in front of a hung backend keeps attracting traffic. You must build health → BGP withdraw automation, and still keep the NVA's own reverse-proxy health checks. |

**Additional production caveats:** the client must enter through ExpressRoute, VPN, or Virtual WAN — the pattern gives nothing to internet clients, and little to clients inside a VNet that follow UDRs rather than BGP-learned routes. Route Server requires its own `RouteServerSubnet`, one Route Server per VNet, both Route Server instances peered, an NVA ASN other than 65515, and multi-hop eBGP support. Limits: 4,000 routes per BGP peer, 1,000 routes toward ExpressRoute with branch-to-branch. Failover is bounded by BGP withdrawal and convergence (Route Server keepalive 60 s / hold 180 s), not by an application health probe. The NVA adds throughput limits, an HA-pair design, a possible asymmetric return path, SNAT/source-IP decisions, and maintenance draining — a self-managed data plane with its own failure domain.

**What this means for multi-region private designs**

1. **Two viable failover mechanisms, not one.** Private DNS record failover (TTL-bound, simple, no new data plane) or ARS + NVA anycast (BGP-bound, faster, self-managed). Choose by RTO and operating model, not by ideology.
2. **No single *managed* private VIP spans regions.** Route Server + NVA gives a single private anycast IP, but you own it. Virtual WAN BGP does not carry the /32 to on-prem.
3. **Private DNS resolves across regions, but resolution is not connectivity.** A private zone can be linked to VNets in multiple regions, but packets still need global VNet peering, VPN, or ExpressRoute between them *(verified: private DNS zones are global resources; global peering carries traffic on the Microsoft backbone)*.
4. **App Gateway Private Link is the closest thing to a managed private cross-region service endpoint.** A private endpoint can live in a VNet in a different region, subscription, or tenant from the gateway, and public inbound can be blocked *(verified)*. It still gives one endpoint per region, not one global endpoint.

**Workarounds, in order of preference**

| Workaround | What it buys | What it costs |
|---|---|---|
| Regional private App Gateway + Azure Private DNS with automated record failover | Simple, native, zone-resilient inside each region | DNS TTL failover; automation is custom code you own |
| **BGP anycast /32 over Azure Route Server + NVA** | Sub-TTL failover; single private IP; no public name at all | Self-managed NVA, BGP and health-withdrawal automation, on-prem steering; 4,000/1,000 route limits |
| App Gateway Private Link per region, consumers hold private endpoints | Cross-VNet/subscription/tenant without full mesh peering; public ingress blocked | One endpoint per region per consumer; DNS records are manual; 5-minute idle timeout on the Private Link |
| Global VNet peering + regional internal LBs | Lowest latency, private, no public exposure | Peering is not transitive; IP overlap blocks it; cross-region data transfer billed |
| ExpressRoute Global Reach for on-prem clients | On-prem reaches both regions privately over Microsoft backbone | Only helps on-prem clients; circuit cost; not a VNet-to-VNet solution |
| F5 BIG-IP DNS / GSLB with private monitors | Health-checked private global name | Third-party product, licence, and operational burden |

### Rejected: Traffic Manager returning private A records

The community article lists this as technically possible but explicitly does not recommend it, and the analysis agrees:

| Reason | Detail |
|---|---|
| Manual failover | The Traffic Manager endpoint is a static private IP; monitoring cannot health-check a private address from the internet, so failover is an operator action |
| Private records resolvable publicly | The A records live in a public DNS zone, so anyone can enumerate internal addresses and confirm the service exists — a direct Model A failure |
| Requires an internet DNS path | Clients must query public DNS, which contradicts an "off-grid" private-only design |
| First-party support is absent | Traffic Manager has no private endpoint type; Azure endpoints require a public IP with a DNS name *(verified)* |

Use it only as a documented emergency runbook, never as the Model A design.

## Naming and certificate exposure

| Risk | Why it matters in Model A | Control |
|---|---|---|
| Public A/CNAME record | Anyone can enumerate the service name and confirm it exists | Do not create a public record at all; keep the name in a private zone |
| `afdverify` / Front Door CNAME | Validation record publishes the intended hostname | Not applicable if Front Door is excluded |
| Public CA certificate | Certificate Transparency logs publish every SAN | Use an internal CA for private-only names; reserve public certs for Model B |
| Shared parent domain | `app.internal.corp` is fine; `app.corp.com` in a public zone is not | Use an internal-only namespace that is not delegated publicly |
| Split-horizon drift | Same name resolving differently in private and public zones can silently expose a path | Use split-horizon only when the service genuinely exists in both models, and review both zones together |
| App Gateway Private Link DNS | Private Link does not create `*.privatelink` records for App Gateway; you must add A records manually *(verified)* | Automate DNS record creation with the private endpoint provisioning |

**Recommendation:** use an internal-only zone such as `app.internal.example` for Model A, linked to the workload VNets and reachable from on-prem through Azure DNS Private Resolver inbound endpoints and conditional forwarders. Use split-horizon only where the same service must be reachable both privately and publicly, and prefer different names (`app.internal.example` vs `app.example.com`) over one name with two answers.

## F5 in each model

| Model | BIG-IP VE | F5 Distributed Cloud |
|---|---|---|
| **A — private** | Yes: internal VIP on a private subnet, no public IP, clients via ExpressRoute/VPN/peering; private DNS points at the VIP; BIG-IP can also be the BGP NVA that advertises a /32 anycast loopback through Azure Route Server (see S1-A-A5). GSLB can monitor private VIPs if the BIG-IP DNS has network reachability | **No as managed global entry** — the Distributed Cloud global anycast frontend is public. A CE site inside the VNet can provide local/internal L7 load balancing, and Distributed Cloud Mesh can provide private connectivity; private cross-region anycast would require an NVA/BGP pattern, not the global frontend |
| **B — public** | Yes: public VIP, optionally behind Azure LB or GWLB for HA/inspection | Yes: global anycast + WAAP, with Azure VNet CE sites as origins |

## What a private design forces

| Consequence | Detail |
|---|---|
| Single region, or DNS- or BGP-bound multi-region | There is no managed private anycast. Multi-region private is DNS failover (TTL-bound) or a self-managed ARS/NVA anycast pattern (BGP-bound, with on-prem steering caveats) |
| Zone resilience can be kept | Internal Standard LB and private App Gateway can be zone-redundant in Australia East |
| Zone resilience is lost if you pin consumers | A private endpoint in one region is a regional object; consumer failover needs a second endpoint and a DNS switch |
| More DNS engineering | Private zones, VNet links, resolver endpoints, conditional forwarders, and TTL tuning become part of the SLA |
| Smaller attack surface, but not zero | Private networks still need identity, segmentation, and egress control; "private" is not "trusted" |

---

# Scenario 1 — Multi-region: Sydney and Melbourne

## 1.1 Requirements and assumptions

| # | Requirement | Priority |
|---|---|---|
| R1.1 | Serve users from both Australia East and Australia Southeast | Must |
| R1.2 | Survive loss of either region without manual DNS surgery | Must |
| R1.3 | Keep application data in Australia | Must |
| R1.4 | Health-check based failover, not operator-driven | Must |
| R1.5 | WAF and DDoS protection at the public edge | Should |
| R1.6 | Predictable latency for Sydney and Melbourne users | Should |
| R1.7 | No single global component that becomes the outage | Should |
| R1.8 | **Model A:** no public IP, public DNS record, or internet-reachable hostname | Must (A) |
| R1.9 | **Model A:** internal name resolvable from corporate network and peered VNets | Must (A) |
| R1.10 | **Model A:** region failover within the stated RTO, without operator intervention | Must (A) |
| R1.11 | **Model B:** WAF, DDoS, TLS, and private origins where possible | Must (B) |

**Assumptions specific to this scenario**

- Sydney–Melbourne round-trip latency is roughly **10–15 ms** (indicative; measure from the actual client networks before relying on it).
- The data tier can be active-passive (writes in Australia East) with a read replica in Australia Southeast. If it cannot, use active-passive at the app tier too.
- Australia Southeast has no availability zones (verified). It is still a full region with its own datacenters and is the paired region for Australia East.
- Model A clients reach Azure through ExpressRoute or VPN, or through peered VNets; there is no internet path by definition.

## 1.2 Model A — Private-only

### 1.2.1 Options

| Option | How it works | Strengths | Weaknesses | Cost shape | Operational effort | Best fit |
|---|---|---|---|---|---|---|
| **A1. Regional private App Gateway + Private DNS failover** | App Gateway v2 with private frontend only in each region; one private zone `app.internal.example` linked to both VNets; automation flips the A record when health probes fail | Native, zone-resilient inside each region; WAF/mTLS still available; no public exposure at all | DNS TTL failover; automation is custom code; one private IP per region | App Gateway capacity + Private DNS + automation compute | Medium | Internal HTTP/HTTPS apps needing L7 |
| **A2. Regional internal Standard LB + Private DNS** | Internal Standard LB with zone-redundant private frontend in each region; same private DNS failover pattern | Cheapest private L4; ultra-low latency; any TCP/UDP; zone-redundant frontend | No L7/WAF/TLS; flow rehash on failover; DNS-bound region failover | LB rules + data + private DNS | Low–medium | Internal TCP/UDP, databases, messaging |
| **A3. App Gateway Private Link per region** | Private-only App Gateway in each region exposed through Private Link; each consumer VNet holds a private endpoint; public inbound blocked | Cross-VNet, cross-subscription, cross-tenant, cross-region; no full mesh peering; public ingress blocked | One private endpoint per region per consumer; DNS records manual; 5-minute idle timeout; more objects to manage | App Gateway + Private Link endpoint/data charges | Medium–high | Many consumer VNets or delegated app ownership |
| **A4. On-prem GSLB + ExpressRoute Global Reach** | Global decision stays on-prem (BIG-IP DNS/Infoblox); Global Reach connects on-prem to both regions; Azure side is regional internal LBs only | Fits existing on-prem DNS/GSLB governance; no Azure global component; works with non-Azure clients | Only serves clients behind the on-prem DNS; no cloud-native failover; circuit dependency | ER circuits + Global Reach + regional LBs | High | On-prem-anchored enterprise with existing GSLB |
| **A5. BGP anycast /32 over Azure Route Server + NVA** | Each region runs a BGP-capable reverse-proxy NVA pair that advertises the same private /32 (e.g. `10.255.0.10/32`) to Route Server with branch-to-branch enabled; Route Server propagates it to the ExpressRoute gateway; on-prem clients use one anycast IP; withdrawal moves traffic in seconds | Sub-TTL failover; one private IP for all regions; **no DNS name at all** for the service; works for HTTP and TCP; no public surface | Self-managed NVA and BGP; health-to-withdrawal automation is yours; on-prem sees AS 12076 (prepend stripped) so nearest steering must be configured on-prem; 4,000 routes/peer and 1,000 routes to ER; NVA throughput and HA are your problem | 2+ NVA VMs per region + Route Server (deployment-hour) + ER circuits | High | On-prem clients, strict RTO below DNS TTL, team able to own BGP/NVA |

**Disqualified in Model A:** Front Door (public endpoint and public DNS name), Traffic Manager (public DNS and internet-originated probes), Global Load Balancer (public frontend only, no internal frontend). **Virtual WAN hub BGP is not a substitute for A5** — a /32 more specific than the VNet address space is not propagated to on-premises *(documented 26 Mar 2025)*.

#### Option A1 — Private App Gateway + Private DNS failover

```mermaid
flowchart TB
    C["Internal clients<br/>corporate, ExpressRoute, peered VNet"] --> DNS["Azure Private DNS<br/>app.internal.example"]
    DNS -->|"A record - active"| AGE["App Gateway v2 private-only<br/>Australia East"]
    DNS -.->|"record update on failure"| AGS["App Gateway v2 private-only<br/>Australia Southeast"]
    AGE --> APP1["App tier<br/>zone-redundant"]
    AGS --> APP2["App tier<br/>single fault domain"]
    APP1 --> DB[("Data tier")]
    APP2 --> DB
```

#### Option A2 — Internal Standard LB + Private DNS failover

```mermaid
flowchart TB
    C["Internal TCP/UDP clients"] --> DNS["Azure Private DNS<br/>app.internal.example"]
    DNS -->|"active private IP"| LBE["Internal Standard LB<br/>zone-redundant - Sydney"]
    DNS -.->|"failover private IP"| LBS["Internal Standard LB<br/>Melbourne"]
    LBE --> APP1["App tier"]
    LBS --> APP2["App tier"]
```

#### Option A3 — App Gateway Private Link per region

```mermaid
flowchart TB
    C1["Consumer VNet A<br/>private endpoint"] --> AGE["App Gateway v2 private-only<br/>Australia East"]
    C2["Consumer VNet B<br/>private endpoint"] --> AGE
    C3["Consumer VNet C<br/>private endpoint - other region"] --> AGS["App Gateway v2 private-only<br/>Australia Southeast"]
    AGE --> APP1["App tier - Sydney"]
    AGS --> APP2["App tier - Melbourne"]
    AGE -.->|"no public inbound"| X["Public internet blocked"]
```

#### Option A4 — On-prem GSLB + ExpressRoute Global Reach

```mermaid
flowchart TB
    C["On-premises clients"] --> GSLB["On-prem GSLB / DNS<br/>health-checked"]
    GSLB --> ER["ExpressRoute Global Reach"]
    ER --> LBE["Internal Standard LB<br/>Australia East"]
    ER --> LBS["Internal Standard LB<br/>Australia Southeast"]
    LBE --> APP1["App tier"]
    LBS --> APP2["App tier"]
```

#### Option A5 — BGP anycast /32 over Azure Route Server + NVA

```mermaid
flowchart TB
    C["On-premises clients<br/>single private anycast IP 10.255.0.10"] --> CE["Customer edge router<br/>learns 10.255.0.10/32 via ExpressRoute<br/>AS 12076"]
    CE --> ER1["ExpressRoute circuit<br/>Sydney"]
    CE --> ER2["ExpressRoute circuit<br/>Melbourne"]
    ER1 --> GW1["ExpressRoute gateway<br/>Australia East"]
    ER2 --> GW2["ExpressRoute gateway<br/>Australia Southeast"]
    GW1 --> ARS1["Azure Route Server<br/>branch-to-branch enabled"]
    GW2 --> ARS2["Azure Route Server<br/>branch-to-branch enabled"]
    ARS1 <--> NVA1["NVA pair - active<br/>HAProxy / BIG-IP + BGP<br/>advertises 10.255.0.10/32"]
    ARS2 <--> NVA2["NVA pair - standby<br/>same /32, longer AS-path"]
    NVA1 --> APP1["App tier<br/>Australia East"]
    NVA2 --> APP2["App tier<br/>Australia Southeast"]
    NVA1 -.->|"health check fails: withdraw /32"| ARS1
```

> The diagram shows the control plane, not a tunnel. The /32 is a loopback; the NVA is a reverse proxy. On-prem receives the prefix with the private ASN stripped, so *which circuit* it prefers is an on-prem local-preference/community decision, not an Azure one.

### 1.2.2 Lens review — Model A

| Lens | Finding |
|---|---|
| **Cloud foundation** | Private DNS zones are global resources and can be linked to VNets in both regions; connectivity still needs global peering or ExpressRoute. App Gateway needs a dedicated subnet per region; Private Link needs a separate subnet from the gateway subnet. For A5, Route Server needs its own `RouteServerSubnet`, both Route Server instances must be peered, and the NVA ASN must not be 65515. |
| **DNS and naming exposure** | No public record exists. The only name is `app.internal.example` in a private zone. Ensure the parent domain is not delegated publicly; do not issue a public certificate for it. On-prem resolution needs a Private Resolver inbound endpoint and a conditional forwarder. |
| **Data path** | Client → private IP (peered/ER) → regional App Gateway or LB → app. No internet hop. Cross-region client traffic stays on the Microsoft backbone via global peering or Global Reach. For A5: on-prem CE → ER circuit → ER gateway → Route Server → NVA reverse proxy → app; return traffic follows the same NVA unless asymmetric routing is designed out. |
| **Identity** | Clients are identified by network location plus app auth (Entra ID/OIDC or mTLS at App Gateway). Do not treat "private network" as authentication. Use managed identity for DNS automation and Key Vault. |
| **Failure mode** | A1/A2 fail over when the DNS record is rewritten. A5 fails over when the NVA withdraws the /32: BGP withdrawal is faster than TTL, but a healthy NVA in front of a hung backend keeps attracting traffic unless health-to-withdrawal automation exists. Route Server maintenance can drop one BGP session — peer both instances. |
| **Limits** | No *managed* private global anycast; A5 is self-managed. App Gateway Private Link idle timeout ~5 minutes; Private Link DNS records are manual; private endpoint is a regional object; DNS TTL bounds A1/A2 failover. A5: 4,000 routes per BGP peer, 1,000 routes to ExpressRoute, NVA throughput and HA are yours. |
| **Cost** | Two regional App Gateways or LBs, private DNS (cheap), Private Link endpoint/data charges if used, automation compute. A5 adds 2+ NVA VMs per region, licences if vendor, and Route Server deployment-hour cost. No Front Door request fees. |
| **Blast radius** | Region loss is handled by DNS switch (A1/A2) or BGP withdrawal (A5). DNS automation failure, or a BGP misconfiguration that withdraws both regions, becomes a new single point of failure; a stale cached record keeps clients on the failed region. |

### 1.2.3 Limitations — Model A

| Limitation | Workaround we propose | Microsoft/F5-documented solution | Status |
|---|---|---|---|
| No **first-party managed** private global L4 or anycast product | Private DNS failover (A1/A2), or a self-managed BGP anycast /32 over Route Server + NVA (A5) | No managed product: global LB frontend is public; Traffic Manager is public DNS; Front Door is a public edge. Route Server + branch-to-branch is documented to propagate NVA routes to ExpressRoute-connected on-premises | **Workaround exists — self-managed** (A5) |
| A5 health is decoupled from the BGP advertisement | Build health → BGP withdraw automation; keep NVA reverse-proxy health checks in the path | The community repos list this as future work, not shipped code; Route Server documents BGP timers, not app health | **Our engineering required** |
| A5 on-prem steering is not nearest-by-AS-path | Configure on-prem local preference per circuit or BGP community; or accept ECMP | Route Server FAQ: ExpressRoute removes private ASNs, on-prem receives the prefix with AS 12076 | **Documented behaviour** |
| A5 adds a self-managed data plane | Active-active NVA pairs, tested draining, throughput sizing, asymmetric-route design | Route Server requires both instances peered, NVA ASN ≠ 65515, multi-hop eBGP | **Documented, but you own it** |
| Virtual WAN BGP cannot carry the /32 to on-premises | Do not use VWAN for this pattern; use Route Server, or terminate the anycast in a hub VNet | "Routes from NVA ... more specific than the virtual network address space ... aren't propagated further to on-premises" (updated 26 Mar 2025) | **Documented limitation** |
| DNS failover is TTL-bound | Low TTL (30–60 s), short health intervals, pre-warmed automation | Azure DNS/Private DNS documents TTL trade-offs; DNS Private Resolver documents resolver failover | **Documented behaviour** |
| Private DNS resolves across regions but does not route | Global VNet peering, VPN, or ExpressRoute between regions | Private DNS zones are global; global peering carries traffic privately | **Documented** |
| App Gateway Private Link creates no DNS records | Create A records in the consumer zone as part of endpoint provisioning | Documented limitation: no automatic `*.privatelink` record; referenced by resource URI | **Documented gap** |
| Private Link idle timeout | TCP keepalive under 300 s | Documented ~5-minute idle timeout | **Documented** |
| On-prem cannot resolve private zones natively | Private Resolver inbound endpoint + conditional forwarder | Documented hybrid DNS pattern | **Shipped** |
| No private certificate transparency alternative if public CA used | Use internal CA for internal-only names | Public CAs must log to CT by industry policy; internal CA avoids it | **Industry constraint** |

### 1.2.4 Recommendation — Model A

**Recommend A1 for HTTP/HTTPS, A2 for TCP/UDP, A3 when consumers span many VNets or subscriptions, and A5 when the RTO is below the DNS TTL and the team can own a BGP/NVA data plane.**

Reasoning: A1 keeps native L7 security while removing every public surface; A2 is the cheapest correct L4 answer; A3 is the right scaling model when the gateway is a shared service and consumers should not be fully peered. A5 is the only option that gives sub-TTL private failover and a service with no DNS name at all, but it trades a managed service for a self-managed one.

**Conditions that flip it**

- RTO shorter than the DNS TTL you can tolerate, and the team can operate BGP/NVA → **A5**; otherwise accept the DNS RTO.
- On-prem already runs an authoritative GSLB → A4.
- Consumers are in many tenants with overlapping IPs → A3 (Private Link allows overlapping consumer address spaces).
- No appetite for a self-managed data plane → stay with A1/A2 and document the failover time.

## 1.3 Model B — Public internet

**Exposure note:** in this model the service has a public hostname by design. Origins should still be private: Front Door Premium Private Link to App Gateway or an internal LB. The public name is the point of the model, not a leak.

### 1.3.1 Options

| Option | How it works | Strengths | Weaknesses | Cost shape | Operational effort | Best fit |
|---|---|---|---|---|---|---|
| **B1. Front Door Premium, active-active** | Anycast HTTP entry at Microsoft edge; two origin groups (one per region) with priority or latency routing; WAF at edge; optional Private Link to App Gateway | No DNS TTL failover lag; global anycast IP; edge WAF/bot/DDoS; caching; fast health probes; private origins available (Premium) | HTTP/HTTPS only; TLS terminates at edge (re-encrypt to origin); caching can move content outside AU if enabled; Premium needed for Private Link/client mTLS | Base fee + requests + egress; integrated egress pricing for Azure origins | Low: policy and origin config; no VMs | Public web apps/APIs needing fast, global, secure entry |
| **B2. Traffic Manager + regional App Gateway** | DNS-based global routing (priority or performance); each region has its own App Gateway v2 with WAF | Cheapest global entry; works with any public endpoint, including non-Azure; no data plane in path | Failover bounded by DNS TTL and resolver caching (typically 30–120 s); no edge WAF/TLS; clients may pin to a stale IP | Per million DNS queries + health checks | Low–medium: TTL and probe tuning, DNS governance | Cost-sensitive, tolerant of ~1–2 min failover, or non-HTTP endpoints fronted by regional L7 |
| **B3. Global Load Balancer (cross-region L4)** | Global tier Standard LB with static anycast public IP; backend pool contains each region's regional Standard LB; 5-second health probes; geo-proximity routing | Protocol-agnostic TCP/UDP; preserves client IP; ultra-low latency via Microsoft backbone; single static IP; shares Standard LB SLA | No HTTP awareness, no WAF, no TLS termination; public frontend only; no internal/private global frontend; no outbound rules; no ICMP; UDP port 3 unsupported | Rules + data processed + public IP | Medium: L4 only, so security and TLS live elsewhere | Non-HTTP workloads, or L4 entry in front of regional L7 |

#### Option B1 — Front Door Premium, active-active

```mermaid
flowchart TB
    U["Users<br/>Sydney and Melbourne"] --> FD["Azure Front Door Premium<br/>anycast IP, WAF, health probes"]
    FD -->|"priority 1 / lowest latency"| AGE["App Gateway v2 WAF<br/>Australia East"]
    FD -->|"priority 2 / failover"| AGS["App Gateway v2 WAF<br/>Australia Southeast"]
    subgraph SYD["Australia East - 3 availability zones"]
        AGE --> APP1["App tier<br/>zone-redundant"]
        APP1 --> DB1["Azure SQL primary<br/>zone-redundant"]
    end
    subgraph MEL["Australia Southeast - no availability zones"]
        AGS --> APP2["App tier<br/>single fault domain"]
    end
    DB1 -.->|"geo-replica, async"| DB2["Azure SQL secondary"]
    APP2 --> DB2
```

#### Option B2 — Traffic Manager + regional App Gateway

```mermaid
flowchart TB
    U["Users"] --> DNS["Traffic Manager profile<br/>priority or performance routing"]
    DNS -->|"healthy endpoint"| AGE["App Gateway v2 WAF<br/>Australia East"]
    DNS -.->|"on failure, after TTL"| AGS["App Gateway v2 WAF<br/>Australia Southeast"]
    AGE --> APP1["App tier<br/>Australia East"]
    AGS --> APP2["App tier<br/>Australia Southeast"]
    APP1 --> DB[("Data tier<br/>primary in Sydney")]
    APP2 --> DB
```

#### Option B3 — Global Load Balancer (cross-region L4)

```mermaid
flowchart TB
    U["TCP / UDP clients"] --> GLB["Global Load Balancer<br/>static anycast public IP<br/>5 s regional health probes"]
    GLB -->|"closest healthy region"| LBE["Regional Standard LB<br/>Australia East"]
    GLB -->|"failover"| LBS["Regional Standard LB<br/>Australia Southeast"]
    LBE --> APP1["App tier<br/>zone-redundant"]
    LBS --> APP2["App tier<br/>single fault domain"]
    APP1 --> DB[("Data tier")]
    APP2 --> DB
```

> Global Load Balancer must be created in a **home region**; the supported home regions are Central US, East Asia, East US 2, North Europe, Southeast Asia, UK South, US Gov Virginia, West Europe, West US, China North 2. **No Australian home region exists**, so the global resource would sit in Southeast Asia while advertising in Australia East and Australia Southeast (both are participating regions). This is a control-plane placement, not a traffic path through Asia. *(verified)*

### 1.3.2 Lens review — Model B

| Lens | Finding |
|---|---|
| **DNS and naming exposure** | Public by design: the service name is in public DNS, the certificate SAN, and Certificate Transparency logs. Front Door adds `*.azurefd.net` plus a custom domain whose validation CNAME is public *(verified)*; Traffic Manager is itself a CNAME chain. Use a dedicated service subdomain, not the corporate apex. |
| **Data path** | Client → anycast edge or DNS answer → regional App Gateway → app. Front Door fails over on health probes without DNS; Traffic Manager waits for TTL expiry; global LB shifts new flows within about 5 s of probe detection. With Front Door Premium Private Link the origin hop is private; Melbourne is not on the Private Link region list, so the Melbourne origin is public-but-restricted or has no private path. |
| **Identity** | Client identity via Entra ID/OIDC at the app or mTLS at App Gateway v2; Front Door supports client mTLS at the edge but not mTLS to origins *(verified)*. Deployment identity is a managed identity; no static secrets in Front Door or App Gateway configuration. |
| **Blast radius** | A global entry failure affects both regions at once. Front Door is a single global control plane but has no data plane in Australia; Traffic Manager is DNS-only, so a bad record affects everyone. Active-active with priority fallback limits regional blast radius but not global-control-plane blast radius. |

**Cloud foundation**

- Landing zone: Front Door and Traffic Manager are global resources — decide the management-group placement and policy exemptions up front. Global LB is regional in deployment but global in behaviour; its home region will be outside Australia.
- Networking: if App Gateway sits behind Front Door Premium with Private Link, the App Gateway can be private-only; otherwise it needs a public listener with restrictive NSG/WAF. Hub-spoke must allow the Front Door private endpoint subnet path.
- DNS: Front Door gives a `*.azurefd.net` name plus custom domains with managed certificates. Traffic Manager is a CNAME and needs an Azure DNS zone or external DNS delegation; plan the apex-domain handling.
- Identity/governance: no workload identity is needed for the data plane, but deployment identity should be a managed identity with scoped RBAC; tag both regional stacks identically so cost and policy reporting split by region.

**Security**

| Threat | Exposure | Control |
|---|---|---|
| Volumetric DDoS | All | Front Door platform DDoS + WAF; DDoS Protection plan for regional VNet |
| L7 injection/XSS/bot | All | WAF policy at Front Door (Premium) and/or App Gateway WAF_v2 |
| Origin bypass | All | Restrict origin to Front Door service tag / Private Link; do not expose App Gateway publicly if not needed |
| Credential/secret theft | All | Managed identities to Key Vault; no secrets in App Gateway or Front Door config |
| Data in transit between regions | B1/B2/B3 | TLS end-to-end; Front Door re-encrypts to origin; App Gateway supports end-to-end TLS and backend mTLS |

- **mTLS gap:** Front Door does **not** support mutual TLS from Front Door to public or Private Link origins *(verified)*. If the origin must authenticate the edge client, terminate mTLS at App Gateway v2 (client cert auth on Standard_v2/WAF_v2) or at F5.
- **Data residency:** Front Door is a CDN. If caching is enabled, content is stored at edge locations outside Australia. For Australian-only data, disable caching on sensitive routes or keep caching to static, non-sensitive assets. Traffic Manager and global LB have no data plane in the path.

**Limits**

| Limit | Value | Effect here |
|---|---|---|
| Front Door profiles per subscription | 500 | Not a constraint |
| Front Door requests per second per profile | 100,000 (15,000 per PoP) | Confirm peak; raise via support if concentrated |
| Front Door origins per group / per profile | 50 / 100 (Standard) or 200 (Premium) | Two regions is trivial |
| Global LB backend pool | 300 regional LBs | Not a constraint |
| Global LB frontend | Public only; **no internal frontend**; no private/ILB in backend | Rules out private cross-region L4 |
| Global LB protocols | TCP/UDP; **no ICMP**; UDP port 3 unsupported; no outbound rules | Health tools using ICMP will fail |
| App Gateway per region per subscription | 1,000 | Check multi-subscription landing zone model |
| Australia Southeast zones | **None** | Melbourne is one fault domain; no zone-redundant design possible there |

**Cost and operability**

- B1 cost is request/egress driven; B2 is DNS-query driven and usually the cheapest at low volume; B3 is data-processed driven and cheapest when traffic is high and L7 features are not needed.
- Failover testing is the main operational task: B1 fails over on health probe without DNS; B2 needs TTL expiry plus resolver behaviour; B3 fails over in about 5 s of probe detection for new flows, but existing flows to a failed region reset.
- Run a quarterly region-failover game day. For B1, test with Front Door's priority override; for B2, flush resolvers; for B3, disable a regional LB's probe port.

### 1.3.3 Limitations — Model B

| Limitation | Workaround we propose | Microsoft-provided solution | Status |
|---|---|---|---|
| No internal/private global L4 frontend | Keep regional internal LBs and route with DNS, app-level discovery, or a self-managed ARS anycast /32 (Model A A5); expose only the public entry globally | Global LB is documented as **public-only**, with no internal frontend and no ILB in backend pool — no managed private alternative; the private anycast pattern is self-managed | **No managed solution; self-managed workaround** |
| Front Door cannot mTLS to origin | Terminate client mTLS at App Gateway v2, or use F5; pass identity via headers with signed tokens | Documented: Front Door does not support mTLS to public or Private Link origins | **Documented gap**; workaround is standard |
| Front Door Private Link not listed in Australia Southeast | Put the Private Link origin in Australia East; keep Melbourne origin public-but-restricted, or accept no private origin there | Front Door Private Link region list includes Australia East, not Australia Southeast *(verified on the private-link page)* | **Documented region gap** — verify at deployment time |
| Cache can move data outside Australia | Disable caching for sensitive routes; cache only static assets | Front Door caching is a product feature; residency is a configuration choice | **Design decision**, not a defect |
| DNS failover slower than health-probe failover | Use low TTL (30–60 s) and short probe intervals; pre-warm; avoid CNAME chains | Traffic Manager documents DNS-based behaviour and TTL trade-offs | **Documented behaviour** |

### 1.3.4 Recommendation — Model B

**Recommend B1: Front Door Premium with active-active regional App Gateways.**

Reasoning: it removes DNS as the failover mechanism (R1.4), puts WAF and DDoS at the edge (R1.5), keeps both origins in Australia (R1.3), and gives a single stable anycast entry (R1.7). Active-active with priority fallback means Melbourne can serve read traffic and absorb Sydney failure, while Sydney remains the write region.

**Conditions that would change it**

- If the workload is not HTTP/HTTPS → use **B3** (global LB), with App Gateway or F5 behind it for TLS/L7.
- If cost is the dominant constraint and ~1–2 minutes of failover is acceptable → **B2**.
- If data must never be cached or terminated outside Australia → **B2 or B3**, not Front Door.
- If Melbourne must be zone-resilient → it cannot be today; the real choice is a third region or accepting single-fault-domain risk in Melbourne.

---

# Scenario 2 — Single region, multiple availability zones

## 2.1 Requirements and assumptions

| # | Requirement | Priority |
|---|---|---|
| R2.1 | Survive loss of one availability zone with no manual action | Must |
| R2.2 | Keep serving at reduced capacity during zone loss | Must |
| R2.3 | Health-check backends and remove failed instances | Must |
| R2.4 | TLS termination and WAF for HTTP workloads | Should |
| R2.5 | No cross-zone latency penalty for latency-sensitive flows | Could |
| R2.6 | **Model A:** no public IP or public DNS name on the balancing layer | Must (A) |
| R2.7 | **Model B:** public entry with WAF and DDoS protection | Must (B) |

**Assumptions**

- Region is **Australia East** (Sydney). Australia Southeast is excluded because it has no zones.
- Backends are VM Scale Sets or VMs spread across zones 1, 2, 3.
- Capacity is provisioned for N−1 zone (i.e., each zone can carry the load of the remaining two).
- Model A clients arrive over ExpressRoute/VPN or from peered VNets; there is no internet path.

## 2.2 Model A — Private-only

### 2.2.1 Options

| Option | How it works | Strengths | Weaknesses | Cost shape | Operational effort | Best fit |
|---|---|---|---|---|---|---|
| **A1. Zone-redundant internal Standard LB + Private DNS** | Internal LB, private frontend only, backend pool across three zones; private DNS A record to the private IP | Cheapest private L4; any TCP/UDP; zone-redundant frontend; preserves client IP | No L7/WAF/TLS; flow rehash when backends change; no health-aware DNS needed (single region) | Rules + data processed | Low | Internal TCP/UDP, databases, message brokers |
| **A2. Zone-redundant private App Gateway v2 + Private DNS** | App Gateway v2 with private frontend only; WAF, TLS, mTLS; private DNS record to the private IP | L7 routing, WAF, TLS offload, client mTLS; zone-redundant; no public surface | Higher fixed cost; dedicated subnet; not for non-HTTP; 3–5 min scale-out on Standard tier | Capacity units + fixed fee | Medium | Internal web apps and APIs |
| **A3. Zonal private stacks + Private DNS** | Separate zonal private gateway/LB per zone; private DNS or client routing selects the stack | Predictable cross-zone latency; independent blast radius; data can be pinned to a zone | Three stacks to pay for and patch; zone loss removes one stack; failover is DNS/client-driven | Multiplies fixed cost | High | Latency-pinned or regulatory workloads |
| **A4. App Gateway for Containers, internal** | AGC with private frontend/private endpoint; AKS backend; WAF and mTLS; zone resilient | Kubernetes-native; private; WAF/mTLS; gateway API | AKS-specific; separate limits; SLA number unverified here | Capacity + requests | Medium | AKS ingress inside the private estate |

**Disqualified in Model A:** public App Gateway frontend (public IP), Front Door, Traffic Manager, global Load Balancer. App Gateway itself is not disqualified — only its public listener is.

#### Option A1 — Zone-redundant internal Standard LB

```mermaid
flowchart TB
    C["Internal clients<br/>ExpressRoute, VPN, peered VNet"] --> DNS["Azure Private DNS<br/>app.internal.example"]
    DNS --> ILB["Internal Standard LB<br/>zone-redundant private frontend"]
    subgraph AZ["Australia East"]
        ILB --> V1["App VM - Zone 1"]
        ILB --> V2["App VM - Zone 2"]
        ILB --> V3["App VM - Zone 3"]
    end
    V1 --> DB[("Zone-redundant data tier")]
    V2 --> DB
    V3 --> DB
```

#### Option A2 — Zone-redundant private App Gateway v2

```mermaid
flowchart TB
    C["Internal HTTPS clients"] --> DNS["Azure Private DNS<br/>app.internal.example"]
    DNS --> AGW["App Gateway v2 private-only<br/>WAF, TLS, mTLS"]
    subgraph AZ["Australia East"]
        AGW --> I1["Instance - Zone 1"]
        AGW --> I2["Instance - Zone 2"]
        AGW --> I3["Instance - Zone 3"]
        I1 --> P["Backend pool<br/>VMSS across 3 zones"]
        I2 --> P
        I3 --> P
    end
    P --> DB[("Zone-redundant data tier")]
```

#### Option A3 — Zonal private stacks

```mermaid
flowchart TB
    C["Internal clients"] --> DNS["Azure Private DNS<br/>zone-specific records"]
    DNS --> G1["Private gateway<br/>Zone 1"]
    DNS --> G2["Private gateway<br/>Zone 2"]
    DNS --> G3["Private gateway<br/>Zone 3"]
    G1 --> A1["App stack - Zone 1"]
    G2 --> A2["App stack - Zone 2"]
    G3 --> A3["App stack - Zone 3"]
```

#### Option A4 — App Gateway for Containers, internal

```mermaid
flowchart TB
    C["Internal clients"] --> DNS["Azure Private DNS"]
    DNS --> AGC["App Gateway for Containers<br/>private frontend"]
    AGC --> AKS["AKS cluster - Australia East"]
    AKS --> P1["Pods - Zone 1"]
    AKS --> P2["Pods - Zone 2"]
    AKS --> P3["Pods - Zone 3"]
    AGC --> WAF["WAF policy"]
```

### 2.2.2 Lens review — Model A

| Lens | Finding |
|---|---|
| **Cloud foundation** | Private frontends need a dedicated gateway subnet; private DNS zone linked to workload VNets and reachable from on-prem via Private Resolver. No public IP means no DDoS-public exposure but also no edge scrubbing — rely on network segmentation and on-prem edge controls. |
| **DNS and naming exposure** | Only `app.internal.example` exists, in a private zone. No public A/CNAME; no public CA certificate. Ensure the zone is not delegated publicly and that on-prem conditional forwarding is scoped to the internal namespace. |
| **Data path** | Client → private IP over ER/VPN/peering → private gateway or internal LB → app. Traffic stays private end to end; cross-zone hops inside the region are on the Azure backbone. |
| **Identity** | Network location is not authentication. Use Entra ID/OIDC at the app, mTLS at App Gateway for service clients, and managed identities for backend access. |
| **Limits** | Zone-redundant internal LB and App Gateway both supported in Australia East. AGC private endpoint supported. Australia Southeast still has no zones. App Gateway private frontend is still subject to 125-instance and 1,000-per-region limits. |
| **Cost** | No public IP or edge service; cost is capacity and data processing. Private DNS is negligible. A2 costs more than A1 at idle. |
| **Blast radius** | Zone loss: remaining zones serve; capacity drops by one third. A3 loses one stack outright. Private DNS misconfiguration can take the whole name down — treat DNS change control as production change control. |

### 2.2.3 Limitations — Model A

| Limitation | Workaround we propose | Microsoft-documented solution | Status |
|---|---|---|---|
| Private frontend cannot be reached from the internet (by design) | Remote users need VPN/ER or a private endpoint; do not add a public listener "just for support" | Private-only App Gateway and internal LB are documented deployment modes | **By design** |
| No public edge DDoS/WAF | Network segmentation, on-prem edge, App Gateway WAF for L7 | App Gateway WAF_v2 works on a private frontend | **Shipped** |
| Private DNS resolution from on-prem | Private Resolver inbound endpoint + conditional forwarder | Documented hybrid DNS pattern | **Shipped** |
| App Gateway scale-out minutes | Pre-scale minimum instances; autoscale headroom | Standard tier 3–5 min; Accelerated preview faster in select regions | **Documented**, region-limited |
| Australia Southeast has no zones | Keep zonal production in Australia East | Region list documents N/A zones | **Hard limit** |
| Private endpoint/AGC DNS records are manual | Automate record creation with deployment | AGC/Private Link do not create DNS records automatically | **Documented gap** |

### 2.2.4 Recommendation — Model A

**Recommend A2 for internal HTTP/HTTPS, A1 for TCP/UDP, A4 for AKS.**

Reasoning: A2 retains WAF, TLS, and client mTLS while exposing only a private IP; A1 is the lowest-cost correct L4 design; A4 is the Kubernetes-native private option. A3 is only justified when cross-zone latency is measurably a problem.

**Conditions that flip it**

- Internal clients need a public name for some legacy reason → that is a Model B requirement, not Model A; do not mix.
- AKS platform → A4.
- Latency pinning mandatory → A3, accepting the cost.

## 2.3 Model B — Public internet

**Exposure note:** the service has a public hostname by design. Keep backends private (private App Gateway backend pool or private endpoints); publish only the gateway.

### 2.3.1 Options

| Option | How it works | Strengths | Weaknesses | Cost shape | Operational effort | Best fit |
|---|---|---|---|---|---|---|
| **B1. Zone-redundant Standard Load Balancer** | Zone-redundant public frontend IP; backend pool spans all three zones; per-flow 5-tuple hash; health probes per backend | L4 any protocol; ultra-low latency; preserves client IP; zone-redundant frontend survives zone loss; 99.99% SLA with 2+ healthy VMs | No L7, no WAF, no TLS termination; flow rehash on backend change resets connections; cross-zone traffic may add latency | Rules + data processed + public IP | Low | TCP/UDP services, internal tiers, non-HTTP |
| **B2. Zone-redundant App Gateway v2 (WAF_v2)** | Instances distributed across 2+ zones; autoscale; L7 routing, TLS, WAF, mTLS; static VIP | L7 routing, WAF, TLS offload, end-to-end TLS, client mTLS; zone-redundant by default in portal; 99.95% SLA when zone-redundant or autoscaling | Higher cost than LB; dedicated subnet required; scale-out takes 3–5 min on Standard tier; not for non-HTTP | Capacity units + fixed fee | Medium | Public web apps, APIs, multi-site hosting |
| **B3. Zonal deployment, one stack per zone** | Separate zonal LB/App Gateway per zone; DNS or global entry distributes across them; each stack pinned to one zone | Predictable cross-zone latency; lets you pin data and compute to a zone; independent blast radius | Three stacks to patch and pay for; zone loss removes one stack entirely; more complex failover; no single VIP unless fronted | Multiplies fixed costs by zone count | High | Latency-critical or regulatory pinning |
| **B4. App Gateway for Containers (AKS)** | Azure-managed L7 data plane outside the cluster; ALB Controller; zone resiliency; WAF, mTLS, Gateway API | Kubernetes-native; zone resilient; WAF and mTLS; private endpoint support; available in Australia East and Southeast | AKS-specific; separate product and limits; SLA number not confirmed here | Capacity + requests | Medium | AKS ingress, especially multi-team platforms |

#### Option B1 — Zone-redundant Standard Load Balancer

```mermaid
flowchart TB
    C["Clients"] --> PIP["Zone-redundant public IP<br/>Standard SKU"]
    PIP --> LB["Standard Load Balancer<br/>zone-redundant frontend"]
    subgraph AZ["Australia East"]
        subgraph Z1["Zone 1"]
            V1["App VM / VMSS instance"]
        end
        subgraph Z2["Zone 2"]
            V2["App VM / VMSS instance"]
        end
        subgraph Z3["Zone 3"]
            V3["App VM / VMSS instance"]
        end
    end
    LB --> V1
    LB --> V2
    LB --> V3
```

#### Option B2 — Zone-redundant App Gateway v2

```mermaid
flowchart TB
    C["HTTPS clients"] --> AGW["App Gateway v2 WAF<br/>zone-redundant, autoscale<br/>static VIP"]
    subgraph AZ["Australia East"]
        AGW --> I1["Instance in Zone 1"]
        AGW --> I2["Instance in Zone 2"]
        AGW --> I3["Instance in Zone 3"]
        I1 --> P["Backend pool<br/>VMSS across 3 zones"]
        I2 --> P
        I3 --> P
    end
    P --> DB[("Zone-redundant data tier")]
```

#### Option B3 — Zonal stacks

```mermaid
flowchart TB
    DNS["DNS / global entry"] --> Z1["Zonal App Gateway<br/>Zone 1"]
    DNS --> Z2["Zonal App Gateway<br/>Zone 2"]
    DNS --> Z3["Zonal App Gateway<br/>Zone 3"]
    Z1 --> A1["App stack<br/>Zone 1"]
    Z2 --> A2["App stack<br/>Zone 2"]
    Z3 --> A3["App stack<br/>Zone 3"]
    A1 --> D1[("Data<br/>Zone 1")]
    A2 --> D2[("Data<br/>Zone 2")]
    A3 --> D3[("Data<br/>Zone 3")]
```

#### Option B4 — App Gateway for Containers

```mermaid
flowchart TB
    C["Clients"] --> AGC["Application Gateway for Containers<br/>managed L7 data plane<br/>zone resilient"]
    AGC --> SVC["Kubernetes Services<br/>AKS in Australia East"]
    subgraph AKS["AKS cluster"]
        SVC --> P1["Pod - Zone 1"]
        SVC --> P2["Pod - Zone 2"]
        SVC --> P3["Pod - Zone 3"]
    end
    AGC --> WAF["WAF policy"]
```

## 2.4 What actually breaks when one zone fails

| Component | Zone-redundant (A1/A2, B1/B2) | Zonal (A3, B3) |
|---|---|---|
| Frontend IP | Survives; remaining zone instances serve | The failed zone's frontend IP is unreachable; DNS must remove it |
| Existing connections | Flows to failed backends reset; clients retry; new flows go to healthy zones | All flows through that stack fail |
| Capacity | Drops by roughly one third; requires N−1 provisioning | Drops by one third with no automatic rebalance |
| App Gateway instances | Remaining instances serve; autoscale adds capacity (3–5 min on Standard tier) | One gateway lost entirely |
| Sticky sessions | Lost for sessions pinned to failed instances unless state is externalised | Lost for that zone's users |
| Data tier | Survives only if the database/Redis is itself zone-redundant | Zone-pinned data is a single point of failure |

> Zone-redundant App Gateway spreads instances across **at least two** zones, and may use two or three depending on regional capacity — it is not a guarantee of exactly three *(verified)*.

### 2.4.1 Lens review — Model B

| Lens | Finding |
|---|---|
| **DNS and naming exposure** | Public by design; the name appears in public DNS and in the certificate SAN/CT logs. Use a dedicated service subdomain and a public CA certificate only for the public listener. Do not reuse the internal name — that creates split-horizon drift and leaks the internal namespace. |
| **Data path** | Client → public frontend (Standard LB or App Gateway) → backend in a private subnet. Zone-redundant frontends keep one VIP across zones; zonal stacks need DNS or a global entry to choose a zone. Public IPs exist only on the balancing layer, never on the app tier. |
| **Identity** | Network location is not authentication. Use Entra ID/OIDC at the app, mTLS at App Gateway v2 for service clients, and managed identity for backend and Key Vault access. Client IP preservation differs: LB preserves it; App Gateway inserts XFF. |
| **Blast radius** | Zone loss removes roughly one third of capacity but the zone-redundant frontend survives. A zonal design loses one stack outright. Public exposure adds internet attack surface that a private design does not have, so WAF/DDoS configuration errors become part of the blast radius. |

**Cloud foundation**

- App Gateway needs a **dedicated subnet** that cannot contain other resource types; plan the address space before deployment, not after.
- Zone-redundant public IPs and LBs are regional resources; keep them in the application landing zone, not the platform subscription, so app teams own their VIP.
- DNS: use Azure DNS alias records to the public IP so a rebuild does not require a DNS change.
- Governance: enforce zone selection via policy (allow zones 1/2/3, deny "no zone" for production), and tag zone placement for capacity reporting.

**Security**

| Threat | Control |
|---|---|
| L7 attacks | WAF_v2 with OWASP CRS and bot rules; Front Door WAF in front if global |
| L3/L4 volumetric | DDoS Protection plan on the VNet; zone-redundant public IP |
| TLS downgrade / weak ciphers | TLS policy on App Gateway, min TLS 1.2, prefer 1.3 where supported |
| Client identity spoofing | mTLS strict mode on App Gateway v2 (client CA), or JWT validation at Front Door/AGC |
| Backend exposure | Private backend subnet; NSG allowing only the App Gateway subnet; private-only App Gateway where possible |
| Secret sprawl | Key Vault references for certificates; managed identity for deployment and backend auth |

**Limits**

| Limit | Value | Effect |
|---|---|---|
| Standard LB frontends / rules / backend pool | 600 / 1,500 / 5,000 | Ample for one app; watch multi-tenant shared LBs |
| Standard LB IP configs per LB | 20,000 across backend pools | Fine |
| App Gateway instances per gateway | 125 (v2) | Autoscale ceiling; raise only via design, not quota |
| App Gateway per region per subscription | 1,000 | Per-app gateways add up in a large estate |
| App Gateway backend targets per pool | 1,200 | Fine for VMSS |
| App Gateway listeners / rules | 200 / 400 | Multi-site hosting can hit listener limits |
| Zone capacity | Regional, not a published quota | Zone failure can expose capacity shortfall; reserve headroom |
| Australia Southeast zones | None | Do not design zone redundancy there |

**Cost and operability**

- B1 bills per rule and per GB processed; B2 bills a fixed capacity floor plus capacity units — idle App Gateway is materially more expensive than an idle LB.
- Zone-redundant LB/App Gateway is not priced at a premium for zones themselves; the cost is in the extra capacity you keep for N−1.
- Operability: App Gateway gives access logs, WAF logs, health probe status, and metrics; LB gives flow-level metrics and health probe status. Both need alerting on probe failures, not just on 5xx.
- Patch cadence: App Gateway is managed; backends are yours. For B3 you own three times the upgrade windows.

### 2.4.2 Limitations — Model B

| Limitation | Workaround we propose | Microsoft-provided solution | Status |
|---|---|---|---|
| Australia Southeast has no zones | Put zone-resilient production in Australia East; use Southeast for region DR only | Region list documents N/A zones; no AZ plan published for Southeast *(verified)* | **Hard platform limit** — no workaround in-region |
| App Gateway scale-out is minutes, not seconds | Pre-scale minimum instances for known peaks; use autoscale with headroom | Standard tier 3–5 min; **Accelerated (Preview)** offers sub-minute scale-out in select regions | Shipped, but preview and region-limited — **verify AU East availability** |
| Zonal App Gateway is not zone-resilient by itself | Deploy separate gateways per zone and route between them (B3) | Documented: zonal gateway needs separate gateways + routing for resilience | **Documented**; it is a design pattern, not a toggle |
| Cross-zone LB rehashes flows | Externalise session state; use retry with idempotency; connection draining | Standard LB behaviour; App Gateway has connection draining on scale-in | **Documented behaviour** |
| No ICMP health checks on Standard LB | Use TCP/HTTP probes | LB probes are TCP/HTTP/HTTPS only | **Documented**; use application-level probes |

### 2.4.3 Recommendation — Model B

**Recommend B2 for HTTP/HTTPS, B1 for TCP/UDP, both zone-redundant, in Australia East only.**

Reasoning: B2 gives WAF, TLS, mTLS, and zone redundancy with the least operational burden. B1 is the right tool where L7 features are not needed and latency matters. Avoid B3 unless latency pinning is a hard requirement — it triples fixed cost and operational surface for a benefit most apps do not need.

**Conditions that would change it**

- If the app is AKS-native → **B4**.
- If cross-zone latency is measurably unacceptable → **B3**, accepting the cost and blast-radius trade-off.
- If the workload must run in Melbourne → zone redundancy is off the table; revisit Scenario 1 or accept single-fault-domain risk.

# Scenario 3 — Azure only (native services)

## 3.1 Requirements and assumptions

| # | Requirement | Priority |
|---|---|---|
| R3.1 | No third-party load balancers or appliances | Must |
| R3.2 | Global entry with failover across AU regions | Must (B); private equivalent where possible (A) |
| R3.3 | L7 routing, TLS, WAF, mTLS where needed | Must |
| R3.4 | L4 for non-HTTP protocols | Should |
| R3.5 | Private connectivity to origins where possible | Should |
| R3.6 | Known, documented limits with workarounds | Must |
| R3.7 | **Model A:** no public IP, public DNS name, or internet-reachable hostname | Must (A) |
| R3.8 | **Model B:** public entry with WAF and DDoS | Must (B) |

**Assumption:** the principal accepts that "Azure only" means some requirements are met by **combining** services (App Gateway + LB + Private DNS), not by one product. In Model A, the combination must contain no public frontend.

## 3.2 Model A — Private-only

### 3.2.1 Options

| Option | How it works | Strengths | Weaknesses | Cost shape | Operational effort | Best fit |
|---|---|---|---|---|---|---|
| **A1. Private App Gateway + Private Link + Private DNS + internal LB** | Private-only App Gateway per region; Private Link endpoints for consumers; private DNS; internal LB for L4 tiers | Full native private stack; L7/WAF/mTLS; cross-VNet/subscription/tenant consumers; public ingress blocked | No *managed* global private entry (A4 is the self-managed alternative); one endpoint per region; manual DNS; more objects | App Gateway + Private Link + LB + DNS | Medium–high | Shared internal web platform |
| **A2. Internal Standard LB + Private DNS** | Zone-redundant internal LB with private frontend; private DNS A record; no L7 | Cheapest; any TCP/UDP; simple; private | No WAF/TLS/HTTP routing; no cross-region global entry | LB rules + data | Low | Internal TCP/UDP services |
| **A3. AGC internal + Private Endpoint** | AGC with private frontend/private endpoint; AKS backends; WAF/mTLS | Kubernetes-native; private; WAF/mTLS; gateway API | AKS-specific; limits; SLA number unverified | AGC capacity + Private Link | Medium | AKS platform |
| **A4. BGP anycast /32 over Azure Route Server + NVA** | NVA reverse-proxy pairs in each region advertise one private /32 to Route Server; on-prem and peered clients use a single private IP; withdrawal moves traffic | Sub-TTL failover; one private IP; no DNS name for the service; HTTP or TCP | Self-managed NVA/BGP; health-to-withdrawal automation; on-prem steering (AS 12076); route limits; NVA throughput | 2+ NVAs per region + Route Server + ER/VPN | High | Strict private RTO; on-prem clients; team owns BGP |
| **A5. API Management in internal VNet mode** | APIM deployed in internal mode behind a private IP; acts as a regional private reverse proxy/API gateway to backends; no public gateway endpoint | Managed L7 policy, auth, throttling, API lifecycle; private; no NVA to patch; developer portal can stay private | **Region-pinned**: the APIM gateway lives in one region, so a regional failure loses entry; not a load balancer; no multi-region anycast; tier that supports internal VNet mode is costly | APIM tier that supports internal VNet mode + VNet | Medium | API estates that already use APIM and accept regional entry |

**Disqualified in Model A:** Front Door (public edge), Traffic Manager (public DNS), global Load Balancer (public frontend only), public App Gateway listener. **Virtual WAN hub BGP is not a route to private on-prem anycast** — more-specific NVA routes are not propagated to on-premises.

#### Option A1 — Private App Gateway + Private Link

```mermaid
flowchart TB
    C1["Consumer VNet - Sydney<br/>private endpoint"] --> AGW["App Gateway v2 private-only<br/>WAF, mTLS"]
    C2["Consumer VNet - Melbourne<br/>private endpoint"] --> AGW2["App Gateway v2 private-only<br/>WAF"]
    AGW --> ILB["Internal Standard LB<br/>app tier"]
    AGW2 --> APP2["App tier - Melbourne"]
    ILB --> APP["App VMs / VMSS"]
    APP --> DB[("Data tier")]
    AGW -.->|"public inbound blocked"| X["Internet"]
```

#### Option A2 — Internal Standard LB + Private DNS

```mermaid
flowchart TB
    C["Internal clients"] --> DNS["Azure Private DNS"]
    DNS --> ILB["Internal Standard LB<br/>zone-redundant"]
    ILB --> APP["App tier"]
    APP --> DB[("Data tier")]
```

#### Option A3 — AGC internal

```mermaid
flowchart TB
    C["Internal clients"] --> PE["Private endpoint"]
    PE --> AGC["App Gateway for Containers<br/>private frontend"]
    AGC --> AKS["AKS - Australia East"]
    AKS --> P["Pods across zones"]
```

#### Option A4 — BGP anycast /32 over Azure Route Server + NVA

```mermaid
flowchart TB
    subgraph ONP["On-premises / private clients"]
        C["Client uses one IP<br/>10.255.0.10"]
        CE["CE router<br/>local preference per circuit"]
    end
    C --> CE
    CE --> ER1["ExpressRoute - Sydney"]
    CE --> ER2["ExpressRoute - Melbourne"]
    ER1 --> GW1["ER gateway<br/>Australia East"]
    ER2 --> GW2["ER gateway<br/>Australia Southeast"]
    GW1 --> ARS1["Azure Route Server 1<br/>branch-to-branch"]
    GW2 --> ARS2["Azure Route Server 2<br/>branch-to-branch"]
    ARS1 <--> NVA1["NVA reverse proxy pair<br/>advertises /32"]
    ARS2 <--> NVA2["NVA reverse proxy pair<br/>same /32, standby"]
    NVA1 --> APP1["App tier - Sydney"]
    NVA2 --> APP2["App tier - Melbourne"]
```

#### Option A5 — API Management in internal VNet mode

```mermaid
flowchart TB
    C["Internal clients<br/>private DNS name"] --> APIM["API Management<br/>internal VNet mode<br/>private gateway IP"]
    APIM --> BE1["Backend service<br/>Australia East"]
    APIM --> BE2["Backend service<br/>Australia Southeast<br/>via VNet peering"]
    APIM --> IDP["Entra ID / OAuth"]
    APIM -.->|"no public gateway endpoint"| X["Internet"]
```

> APIM is a regional reverse proxy, not a load balancer across regions. The author's Option 6b makes the same point: it is VNet-pinned, so a region failure needs a second APIM and a DNS/routing switch. It is listed here because it is a legitimate private L7 entry for API estates, not because it solves multi-region entry.

### 3.2.2 Lens review — Model A

| Lens | Finding |
|---|---|
| **Cloud foundation** | Private DNS zones linked to all consumer VNets; Private Resolver for on-prem; global peering or ER for connectivity. Private Link subnets must be separate from the App Gateway subnet. |
| **DNS and naming exposure** | Only private names exist. App Gateway Private Link does not create DNS records — provision A records with the endpoint. Do not create a public zone for the same name. |
| **Data path** | Consumer → private endpoint → App Gateway → internal LB → app. No internet. Cross-region consumers hit a regional private endpoint; traffic crosses on the Microsoft backbone only if the consumer VNet is peered or connected. For A4: client → ER/VPN → Route Server → NVA reverse proxy → app. For A5: client → APIM private IP → backend, all inside the VNet. |
| **Identity** | Managed identities for deployment and Key Vault; client identity via Entra ID/OIDC or mTLS. Private network is not authentication. APIM can enforce OAuth/JWT and subscription keys, but should not be the only control. |
| **Failure mode** | A1/A2 fail over when DNS is rewritten or the consumer switches endpoint; A5 loses its region with the APIM instance; A4 fails over on BGP withdrawal, but only if health-to-withdrawal automation is built. A healthy NVA in front of a failed backend keeps the /32 advertised. |
| **Limits** | No *managed* private global L4/anycast; A4 is self-managed. Private Link idle timeout ~5 min; one endpoint per region; App Gateway 1,000/region/subscription; internal LB 5,000 backend pool. A4: 4,000 routes per peer, 1,000 routes to ExpressRoute; Route Server needs `RouteServerSubnet` and an NVA ASN other than 65515. |
| **Cost** | No Front Door fees; Private Link endpoint and data processing charges; App Gateway capacity; private DNS negligible. A4 adds NVA VMs and Route Server deployment cost; A5 adds APIM tier cost, which is material at Premium. |
| **Blast radius** | A regional private endpoint failure isolates that consumer path; DNS records are a shared dependency; Private Link approval is an operational gate. A4 concentrates risk in a self-managed NVA tier and in BGP automation; a bad withdrawal can black-hole both regions. |

### 3.2.3 Limitations — Model A

| Limitation | Workaround we propose | Microsoft-provided solution | Status |
|---|---|---|---|
| No **first-party managed** private global L4 or anycast | Regional private frontends + private DNS automation, or self-managed ARS anycast + NVA (A4) | No managed product; global LB, TM and FD are public. Route Server branch-to-branch does propagate NVA routes to ExpressRoute-connected on-premises | **Workaround exists — self-managed** (A4) |
| A4 on-prem steering is not AS-path based | On-prem local preference per circuit or BGP community; or ECMP | Route Server FAQ: ExpressRoute strips private ASNs; on-prem sees AS 12076 | **Documented behaviour** |
| A4 health-to-withdrawal is custom | Build automation; keep NVA health checks | Community repos list it as future work; Route Server documents BGP, not app health | **Our engineering** |
| VWAN BGP does not carry the /32 to on-prem | Use Route Server, not VWAN, for this pattern | Documented: more-specific NVA routes are not propagated to on-premises (26 Mar 2025) | **Documented limitation** |
| APIM is regional | Deploy a second APIM and switch DNS/routing; or front with A1 | APIM internal mode is VNet/region-pinned | **Product architecture** |
| Private Link DNS not automatic | Create A records in consumer zones; automate with deployment | Documented: no `*.privatelink` record for App Gateway Private Link | **Documented gap** |
| Private Link idle timeout | TCP keepalive < 300 s | Documented ~5-minute timeout | **Documented** |
| Private endpoints are regional | One endpoint per region per consumer; DNS switch for failover | App Gateway Private Link supports cross-region endpoints, not a global endpoint | **Documented** |
| On-prem name resolution | Private Resolver inbound endpoint + conditional forwarder | Shipped | **Shipped** |
| No public WAF/DDoS edge | App Gateway WAF_v2 on private frontend; network segmentation | WAF works on private frontends | **Shipped** |
| Quota ceilings | Shard by subscription; raise via support | Documented quotas | **Documented** |

### 3.2.4 Recommendation — Model A

**Recommend A1 for internal HTTP/HTTPS, A2 for TCP/UDP, A3 for AKS, A4 when a sub-TTL private RTO is mandatory, and A5 only when APIM is already the API platform.**

Reasoning: A1 is the only managed combination that gives private L7, WAF, mTLS, cross-VNet consumers, and zone resilience. A2 is the correct cheap L4 answer. A3 keeps the model Kubernetes-native. A4 is the only option that removes the DNS TTL, at the cost of owning the NVA/BGP data plane. A5 is a legitimate private API gateway but does not solve regional entry.

**Conditions that flip it**

- Consumers need a global private VIP and the RTO is below the DNS TTL → A4, accepting the operational burden; VWAN is not an alternative.
- Only L4 is needed → A2, with far less operational surface.
- AKS → A3.
- API platform already standardised on APIM and regional entry is acceptable → A5.

## 3.3 Model B — Public internet

**Exposure note:** the service is intentionally public. Origins should still be private: Front Door Premium Private Link to App Gateway or an internal LB; App Gateway backend in a private subnet.

### 3.3.1 Options

| Option | How it works | Strengths | Weaknesses | Cost shape | Operational effort | Best fit |
|---|---|---|---|---|---|---|
| **B1. Front Door Premium + App Gateway v2 + Standard LB** | Anycast L7 edge → regional WAF/L7 → L4 internal tiers; Private Link to App Gateway/ILB | Full native stack; edge WAF/DDoS; private origins; mTLS at App Gateway; zone redundancy in Sydney | Most components; two TLS hops; Front Door Premium cost; no mTLS at the edge-to-origin hop | Base + requests + capacity units + LB data | Medium | Public web/API with strong security requirements |
| **B2. Traffic Manager + App Gateway v2 + Standard LB** | DNS global routing → regional L7 → L4 tiers | Cheapest global entry; simple; works with any endpoint | DNS failover lag; no edge WAF; no anycast; client IP handling differs | DNS queries + App Gateway + LB | Low–medium | Cost-first, failover tolerance ~1–2 min |
| **B3. Global Load Balancer + regional Standard LB** | L4 anycast global IP → regional L4 → backends | Protocol-agnostic; lowest latency; client IP preserved; single static IP | No L7/WAF/TLS; public frontend only; no internal global LB; no ICMP/UDP3/outbound rules | LB rules + data | Medium | Non-HTTP, gaming, MQTT, custom TCP |
| **B4. AGC + Front Door (AKS)** | Front Door → App Gateway for Containers → AKS services | Kubernetes-native L7; WAF, mTLS, Gateway API; zone resilient; private endpoints | AKS-specific; AGC limits; fewer regions/features than App Gateway | AGC capacity + Front Door | Medium | Container platform teams |

#### Option B1 — Front Door + App Gateway + Standard LB

```mermaid
flowchart TB
    U["Internet"] --> FD["Front Door Premium<br/>WAF, anycast, Private Link origin"]
    FD -->|"private endpoint"| AGW["App Gateway v2 WAF<br/>Australia East"]
    FD -->|"failover"| AGW2["App Gateway v2 WAF<br/>Australia Southeast"]
    AGW --> ILB["Internal Standard LB<br/>app tier"]
    ILB --> APP["App VMs / VMSS"]
    APP --> DB[("Azure SQL / Redis")]
    AGW2 --> APP2["App tier - Melbourne"]
```

#### Option B2 — Traffic Manager + App Gateway

```mermaid
flowchart TB
    U["Internet"] --> TM["Traffic Manager<br/>priority routing"]
    TM --> AGW["App Gateway v2 WAF<br/>Australia East"]
    TM -.-> AGW2["App Gateway v2 WAF<br/>Australia Southeast"]
    AGW --> APP["App tier"]
    AGW2 --> APP2["App tier"]
    APP --> DB[("Data tier")]
    APP2 --> DB
```

#### Option B3 — Global Load Balancer + regional LB

```mermaid
flowchart TB
    U["TCP / UDP clients"] --> GLB["Global Load Balancer<br/>anycast public IP"]
    GLB --> RLB["Regional Standard LB<br/>Australia East"]
    GLB --> RLB2["Regional Standard LB<br/>Australia Southeast"]
    RLB --> APP["App tier - zone-redundant"]
    RLB2 --> APP2["App tier - Melbourne"]
    APP --> DB[("Data tier")]
    APP2 --> DB
```

#### Option B4 — Front Door + App Gateway for Containers

```mermaid
flowchart TB
    U["Internet"] --> FD["Front Door Premium<br/>WAF"]
    FD --> AGC["App Gateway for Containers<br/>managed L7"]
    AGC --> AKS["AKS cluster<br/>Australia East"]
    AKS --> P1["Pods - Zone 1"]
    AKS --> P2["Pods - Zone 2"]
    AKS --> P3["Pods - Zone 3"]
```

## 3.4 Native limitations — the honest list

| # | Limitation | Model | Workaround we propose | Microsoft-provided solution? | Status |
|---|---|---|---|---|---|
| 1 | No **managed private global L4**; global LB frontend is public and cannot include an ILB | A | Regional ILBs + private DNS; or self-managed ARS anycast + NVA | Documented as unsupported; no managed private global LB | **Gap for managed; workaround exists** |
| 2 | **No managed private global anycast L7** | A | Regional private App Gateway + private DNS; or ARS anycast + NVA reverse proxy | No managed product; Route Server + branch-to-branch can propagate an NVA /32 to on-prem | **Self-managed workaround (A4)** |
| 3 | **Front Door is public by construction** | A | Exclude Front Door; use private App Gateway | Private Link privatises origins only | **Gap** |
| 4 | Traffic Manager requires public endpoints | A | Use private DNS + automation, ARS anycast + NVA, or F5 GSLB | No private endpoint type; TM returning private A records is a manual, publicly-resolvable anti-pattern | **Gap** |
| 5 | No global anycast for L4 HTTP without Front Door | B | Global LB for TCP; Front Door for HTTP | Two shipped products | **Shipped** |
| 6 | Front Door **cannot mTLS to origin** | B | Terminate client mTLS at App Gateway v2 | Documented limitation | **Gap** with clean workaround |
| 7 | **SNI / multi-tenant TLS** | B | App Gateway multi-site listeners with SNI | Shipped | **Shipped** |
| 8 | **Outbound SNAT exhaustion** | A, B | NAT Gateway; outbound rules | Shipped | **Shipped** |
| 9 | **Zone guarantee in Australia Southeast** | A, B | None in-region; use Australia East | Region list: no AZs | **Hard limit** |
| 10 | **Quota ceilings** (App Gateway 1,000/region/subscription; 125 instances; 1,200 backends; Front Door 100k RPS/profile) | A, B | Shard; raise via support; pre-scale | Documented | **Documented** |
| 11 | **Gateway Load Balancer no East-West** | A, B | GWLB north-south only; Azure Firewall for East-West | Documented | **Gap** |
| 12 | Global LB **no ICMP, no UDP port 3, no outbound rules, no NAT64** | B | Separate health checks; NAT Gateway | Documented | **Gap**, protocol-specific |
| 13 | Front Door **Private Link not listed in Australia Southeast** | B | Origin Private Link in Australia East | Region list published | **Region gap** |
| 14 | Front Door WAF body/header limits (128 KB / 64 KB) | B | Keep payloads within limits | Documented quotas | **Documented** |
| 15 | App Gateway Private Link does not create DNS records | A | Create A records with endpoint provisioning | Documented | **Documented gap** |
| 16 | App Gateway v1 retired (28 Apr 2026) | A, B | Use v2 only | Documented retirement | **Resolved by v2** |

## 3.5 Lens review — Model B

| Lens | Finding |
|---|---|
| **DNS and naming exposure** | Public by design: the service name appears in public DNS and in the certificate SAN, and in Certificate Transparency logs. That is acceptable in Model B but must be a conscious decision. Use a dedicated subdomain per service so the public zone does not reveal the internal estate. Front Door `*.azurefd.net` can front a custom domain, but the custom-domain validation CNAME is public *(verified)*. |
| **Data path** | Client → anycast edge (Front Door or global LB) → regional App Gateway/LB → app. With Front Door Premium Private Link the origin hop is private; without it, the origin hop crosses the internet and must be locked to the Front Door service tag. Front Door caching, if enabled, stores content at edge sites outside Australia. |
| **Identity** | No network identity is assumed. Client identity comes from Entra ID/OIDC at the app, mTLS at App Gateway v2, or Front Door client mTLS (Premium). Workload identity is a managed identity for deployment and Key Vault; no shared secrets in configuration. |
| **Blast radius** | A global entry failure affects all regions at once — Front Door and Traffic Manager are single global control planes. A regional App Gateway failure removes one region; Front Door health probes then shift traffic. Double WAF can block legitimate traffic if both layers are in blocking mode without tuning. |

**Cloud foundation**

- One landing-zone pattern: platform subscription owns hub, DDoS plan, Azure Firewall, Private DNS; application landing zones own Front Door/App Gateway/LB and their public IPs.
- Global resources (Front Door, Traffic Manager) need a policy-exempt scope because region-pinning policy does not apply.
- DNS: Azure DNS zones per application, alias records to Front Door/App Gateway; Private DNS zones for Private Link origins.
- Identity: deployment via workload identity federation in CI; no shared secrets; Key Vault for certificates with managed identity access.

**Security**

- Defense in depth: Front Door WAF (edge) → App Gateway WAF (regional) → NSG → app. Two WAFs are justified when the origin is reachable via another path; otherwise one WAF plus private origin is enough and avoids double-inspection cost.
- DDoS: Front Door absorbs L3/L4 at the edge; DDoS Protection plan covers the VNet for non-HTTP paths.
- mTLS: App Gateway v2 strict mode for client certs; Front Door Premium supports client-to-Front Door mTLS but not origin mTLS.
- Private exposure: Front Door Premium Private Link to App Gateway or ILB; App Gateway private-only deployment removes the public listener.
- Secrets: certificates in Key Vault; no PFX in repos; rotate via automation.

**Limits and SLA**

| Service | SLA | Basis |
|---|---|---|
| Standard Load Balancer | 99.99% | Requires at least two healthy backend VMs; excludes SNAT exhaustion and NSG blocks |
| Application Gateway v2 | 99.95% | Must be zone-redundant **or** autoscaling |
| Front Door | 99.99% | Independent measurement per SLA terms; not end-to-end app availability |
| Traffic Manager | 100% DNS query response | Only if clients retry failed DNS requests |
| App Gateway for Containers | **Unverified here** | Check the current SLA page before relying on a number |
| Global Load Balancer | Shares Standard LB SLA | Documented |

**Cost and operability**

- B1 has the highest fixed cost (Front Door Premium + App Gateway capacity + LB) but the lowest operational risk.
- B2 trades failover speed for cost; B3 is cheapest per GB at high L4 volume.
- Operability: three control planes to monitor. Standardise dashboards (Front Door health, App Gateway probe status, LB SYN drops) and alert on origin health, not only on client errors.
- Change safety: use Front Door rules engine for canary weighting; App Gateway for path-based blue/green; LB for L4 cutover.

## 3.6 Recommendation

**Model A: A1 for HTTP/HTTPS, A2 for TCP/UDP, A3 for AKS, A4 for sub-TTL private RTO, A5 where APIM is the platform. Model B: B1 for the stated requirements; B3 if the workload is non-HTTP.**

Reasoning: A1 is the only managed private design that keeps L7 security and cross-VNet reach; A2 is the cheap L4 alternative; A4 is the only way to remove the DNS TTL, at the cost of owning the NVA/BGP data plane. B1 is the only native public combination that covers global anycast, edge WAF, private origins, regional WAF, mTLS, and zone redundancy. B3 is the correct native answer where L7 is irrelevant.

**Conditions that would change it**

- Non-HTTP protocol → A2 / B3, with security at the network layer.
- AKS-first platform → A3 / B4.
- Hard requirement for private cross-region failover below the DNS TTL → **A4** (Route Server + NVA); Virtual WAN does not carry the /32 to on-premises, and there is no managed product.
- The team cannot own a BGP-speaking NVA → stay with A1 and document the DNS RTO.

# Scenario 4 — Azure + F5 together

## 4.1 Requirements and assumptions

| # | Requirement | Priority |
|---|---|---|
| R4.1 | Retain F5 capability (advanced L7, WAF, inspection, GSLB) | Must |
| R4.2 | Use Azure native services where they are better (edge, DDoS, identity) | Should |
| R4.3 | Clear support boundary between Microsoft and F5 | Must |
| R4.4 | No asymmetric traffic through stateful appliances | Must |
| R4.5 | Multi-region failover | Must (B); private equivalent (A) |
| R4.6 | **Model A:** no public IP on any balancing layer, no public DNS name | Must (A) |
| R4.7 | **Model B:** public entry with WAF/DDoS | Must (B) |

**Assumptions**

- F5 is licensed (BYOL or marketplace PAYG) and the team has BIG-IP skills.
- The F5 estate may be BIG-IP VE, F5 Distributed Cloud, or both.
- The principal accepts two vendors in the critical path.
- Model A clients arrive over ExpressRoute/VPN or peered VNets.

## 4.2 Model A — Private-only

### 4.2.1 Options

| Option | How it works | Strengths | Weaknesses | Cost shape | Operational effort | Best fit |
|---|---|---|---|---|---|---|
| **A1. Private App Gateway → BIG-IP VE internal VIP** | Private-only App Gateway (WAF) in front; F5 pair with internal VIP (no public IP); private DNS to the gateway | Best native + F5 combination; WAF at two layers; private end to end; F5 iRules preserved | Two TLS terminations; double WAF; F5 pair HA constraint; more hops | App Gateway + F5 licences + VMs | High | Internal HTTP with complex L7 policy |
| **A2. BIG-IP VE internal VIP as edge + internal Azure LB** | F5 internal VIP is the L7 entry; Azure internal LB for app tiers; private DNS | F5 owns all L7 policy consistently with on-prem; no Azure public surface | F5 is the outermost private failure domain; HA pair confined; no Azure edge DDoS/WAF | F5 licences + VMs + LB | High | F5-centric operating model, private |
| **A3. App Gateway Private Link → BIG-IP VE** | Private-only App Gateway exposed via Private Link; consumers hold private endpoints; F5 behind | Cross-VNet/subscription/tenant without full mesh; public blocked; F5 kept | Per-region endpoints; manual DNS; 5-min idle timeout; more objects | App Gateway + Private Link + F5 | High | Shared internal platform with many consumers |
| **A4. GWLB inspection + internal LB** | Internal/app LB entry; Gateway Load Balancer chains BIG-IP VE in network mode for inspection; private only | Traffic symmetry without SNAT; transparent inspection; scales horizontally | GWLB network mode only; no East-West; no L7 proxy features in this path | GWLB + F5 VMs + licences | High | IPS/firewall insertion, not L7 LB |
| **A5. BIG-IP VE as the BGP anycast NVA over Route Server** | BIG-IP VE (or an HAProxy/ExaBGP pair) advertises one private /32 to Azure Route Server with branch-to-branch; BIG-IP is also the reverse proxy; on-prem uses a single private IP | Sub-TTL failover; single private IP; no DNS name at all; reuses F5 L7 policy; supports HTTP and TCP | F5 must support dynamic routing/route health injection in the chosen VE tier; HA pair still constrained by availability set; on-prem steering (AS 12076); self-managed BGP | F5 licences + VMs + Route Server + ER | Very high | F5-standardised estate with a strict private RTO |

> A5 is the F5 variant of the S1-A-A5 pattern; the diagram, evidence and caveats are the same, with BIG-IP replacing HAProxy. Confirm that the licensed BIG-IP VE tier supports the BGP/route-advertisement feature you intend to use — that is a licensing question, not an Azure one.

**Disqualified in Model A:** Front Door (public edge), Traffic Manager (public DNS), global Load Balancer (public frontend), F5 Distributed Cloud global anycast (public frontend). Distributed Cloud CE sites can still provide local private L7 inside the VNet.

#### Option A1 — Private App Gateway → BIG-IP VE internal VIP

```mermaid
flowchart TB
    C["Internal clients<br/>ER, VPN, peered VNet"] --> DNS["Azure Private DNS"]
    DNS --> AGW["App Gateway v2 private-only<br/>WAF"]
    AGW --> F5A["BIG-IP VE active<br/>internal VIP, proxy mode"]
    AGW -.-> F5B["BIG-IP VE standby<br/>config sync"]
    F5A --> APP["App tier"]
    F5B -.-> APP
    APP --> DB[("Data tier")]
```

#### Option A2 — BIG-IP VE internal VIP as edge

```mermaid
flowchart TB
    C["Internal clients"] --> DNS["Azure Private DNS"]
    DNS --> F5["BIG-IP VE internal VIP<br/>no public IP"]
    F5 --> ILB["Internal Standard LB"]
    ILB --> APP["App tier"]
    APP --> DB[("Data tier")]
```

#### Option A3 — App Gateway Private Link → BIG-IP VE

```mermaid
flowchart TB
    C1["Consumer VNet A<br/>private endpoint"] --> AGW["App Gateway private-only<br/>Private Link"]
    C2["Consumer VNet B<br/>private endpoint"] --> AGW
    AGW --> F5["BIG-IP VE internal VIP"]
    F5 --> APP["App tier"]
```

#### Option A4 — GWLB inspection

```mermaid
flowchart TB
    C["Internal clients"] --> ILB["Internal Standard LB"]
    ILB -->|"chained"| GWLB["Gateway Load Balancer"]
    GWLB --> F5["BIG-IP VE - network mode"]
    F5 --> GWLB
    GWLB --> ILB
    ILB --> APP["App tier"]
```

### 4.2.2 Lens review — Model A

| Lens | Finding |
|---|---|
| **Cloud foundation** | F5 sits in a dedicated NVA subnet with UDRs; App Gateway needs its own subnet; Private Link needs a third subnet. Private DNS zone linked to all consumer VNets, Private Resolver for on-prem. |
| **DNS and naming exposure** | Only private names. F5 virtual servers must not have public IPs; disable the default public management path. GSLB records stay in the private zone. |
| **Data path** | Client → private IP → App Gateway or F5 → app. If F5 is behind App Gateway, two TLS terminations; use end-to-end TLS and preserve client identity via headers. |
| **Identity** | BIG-IP admin via Entra ID federation, private management; app identity via OIDC/mTLS; Azure deployment via managed identity. |
| **Limits** | F5 HA config sync requires same availability set (zone confinement); GWLB no East-West; Private Link 5-min idle; Distributed Cloud has no private global entry. A5 adds Route Server limits (4,000 routes/peer; 1,000 to ER) and requires F5 licensing that supports dynamic routing/route advertisement. |
| **Cost** | Two L7 layers (App Gateway + F5) plus F5 licences and VMs; highest fixed cost of all private options. |
| **Blast radius** | F5 pair failure removes the inner L7 tier; App Gateway failure removes the entry; DNS automation failure removes the name. Three failure domains to monitor. |

### 4.2.3 Limitations — Model A

| Limitation | Workaround we propose | Microsoft/F5-documented solution | Status |
|---|---|---|---|
| F5 HA pair confined by availability set | Standalone VEs per zone behind internal LB/GWLB, or GSLB across regions | F5 config sync requires same availability set | **Documented; design around it** |
| GWLB network mode only | Use GWLB only for inspection; L7 on App Gateway/F5 VIP | F5 documents proxy mode as not GWLB-supported | **Documented** |
| GWLB no East-West | Azure Firewall or F5 with UDR for East-West | Microsoft NVA HA guidance | **Documented** |
| Distributed Cloud has no private global entry | CE-site local LB only, or BIG-IP/HAProxy as the ARS anycast NVA (A5); global name via private DNS/GSLB | Distributed Cloud global LB is public anycast; private anycast requires the NVA/BGP pattern | **No managed fix; self-managed workaround (A5)** |
| Private Link DNS manual | Create A records with endpoint provisioning | Documented | **Documented gap** |
| Double WAF/TLS complexity | Tune one WAF to detect-only; define ownership; preserve XFF/SNI | Design choice | **Design** |
| Support boundary | Contractual clarity; one incident owner | Vendor contracts | **Contractual** |

### 4.2.4 Recommendation — Model A

**Recommend A1 when F5 must stay and the app is HTTP; A2 if F5 must own all private L7 policy; A4 only for inspection; A5 when sub-TTL private failover is mandatory and F5 licensing covers the BGP pattern.**

Reasoning: A1 keeps Azure's WAF and private entry while preserving F5's advanced L7 closest to the app. A2 makes F5 the private edge and removes Azure's L7 layer, which is simpler but concentrates risk. A3 is the right choice when consumers span many VNets/subscriptions. A5 removes the DNS TTL but adds Route Server, BGP automation, and an on-prem steering decision.

**Conditions that flip it**

- Consumers span many tenants/overlapping IPs → A3.
- Requirement is transparent inspection, not L7 → A4.
- F5 cannot support a resilient HA path beyond CFE → reduce F5 to a non-critical tier.
- RTO is below the DNS TTL, and F5 VE licensing supports route advertisement → A5; otherwise stay with A1 and document the RTO.

## 4.3 Model B — Public internet

**Exposure note:** the service is public by design. If F5 is the edge (B2), it owns the public IP and must carry the WAF/DDoS burden; if Azure is the edge (B1), origins can be private via Private Link.

### 4.3.1 Options

| Option | How it works | Strengths | Weaknesses | Cost shape | Operational effort | Best fit |
|---|---|---|---|---|---|---|
| **B1. Front Door → App Gateway → BIG-IP VE (proxy)** | Azure owns edge; App Gateway WAF; BIG-IP does advanced L7/iRules/inspection; BIG-IP HA pair behind App Gateway | Best of both; F5 iRules and advanced L7 preserved; Azure WAF at edge and region; private origins | Two TLS terminations; double WAF cost; F5 HA pairing constraints; more hops | Front Door + App Gateway + F5 licences + VMs | High | Existing F5 investment, complex L7 policy |
| **B2. BIG-IP VE as internet edge + Azure LB internal** | BIG-IP public VIPs, HA via CFE; F5 DNS/GSLB across regions; Azure Standard LB for internal tiers | F5 owns all inbound policy; consistent with on-prem F5 ops; Azure LB for internal only | F5 is the outermost failure domain; Azure DDoS/WAF not at edge; HA constraints; cost | F5 licences + VMs + LB + egress | High | F5-centric operating model, hybrid consistency |
| **B3. F5 Distributed Cloud + Azure VNet sites** | F5 global anycast/WAAP; CE sites in Azure VNets; origin pools to app or internal LB | Global anycast without building GSLB; managed WAAP; private origin options; multi-cloud | Another platform to operate; subscription cost; Azure-native WAF/DDoS still needed for non-HTTP | Subscription + CE nodes + egress | Medium–high | Global app with F5 standardisation |
| **B4. Azure edge + F5 GWLB inspection** | Front Door/LB entry; Gateway Load Balancer inserts BIG-IP VE transparently for inspection (network mode) | Traffic symmetry without SNAT; transparent bump-in-the-wire; scales horizontally | GWLB network mode only; no East-West; no L7 proxy features; VXLAN complexity | GWLB + F5 VMs + licences | High | Firewall/IPS/transparent inspection |

#### Option B1 — Front Door → App Gateway → BIG-IP VE

```mermaid
flowchart TB
    U["Internet"] --> FD["Front Door Premium<br/>WAF, anycast"]
    FD --> AGW["App Gateway v2 WAF<br/>regional L7"]
    AGW --> F5A["BIG-IP VE active<br/>proxy mode, iRules"]
    AGW -.-> F5B["BIG-IP VE standby<br/>config sync"]
    F5A --> APP["App tier"]
    F5B -.-> APP
    APP --> DB[("Data tier")]
```

#### Option B2 — BIG-IP VE as edge, Azure LB internal

```mermaid
flowchart TB
    U["Internet"] --> GSLB["F5 GSLB / BIG-IP DNS<br/>global routing"]
    GSLB --> F5E["BIG-IP VE pair<br/>Australia East<br/>public VIP"]
    GSLB --> F5S["BIG-IP VE pair<br/>Australia Southeast<br/>public VIP"]
    F5E --> ILB["Azure Standard LB<br/>internal"]
    F5S --> ILB2["Azure Standard LB<br/>internal"]
    ILB --> APP["App tier"]
    ILB2 --> APP2["App tier"]
```

#### Option B3 — F5 Distributed Cloud + Azure VNet sites

```mermaid
flowchart TB
    U["Global users"] --> XC["F5 Distributed Cloud<br/>global anycast + WAAP"]
    XC --> CE1["CE site<br/>Azure VNet - Sydney"]
    XC --> CE2["CE site<br/>Azure VNet - Melbourne"]
    CE1 --> APP1["App tier / internal LB"]
    CE2 --> APP2["App tier / internal LB"]
    APP1 --> DB[("Data tier")]
    APP2 --> DB
```

#### Option B4 — Azure edge + F5 via Gateway Load Balancer

```mermaid
flowchart TB
    U["Internet"] --> SLB["Standard public LB"]
    SLB -->|"chained"| GWLB["Gateway Load Balancer<br/>VXLAN, flow symmetry"]
    GWLB --> F5["BIG-IP VE cluster<br/>network mode inspection"]
    F5 --> GWLB
    GWLB --> SLB
    SLB --> APP["App tier"]
```

## 4.4 Where F5 genuinely adds value over native

| Capability | Native Azure | F5 advantage |
|---|---|---|
| Advanced L7 policy | App Gateway rules, rewrites, redirects | iRules: arbitrary programmable traffic logic, header/body manipulation, protocol edge cases |
| Global server load balancing | Front Door / Traffic Manager | Mature GSLB with granular topology, persistence, and hybrid endpoint support |
| Inspection / transparent proxy | Azure Firewall (L3/L4 + FQDN), App Gateway WAF (L7) | Full proxy with deep inspection, IPS integration, and consistent policy with on-prem |
| Multi-cloud / hybrid consistency | Per-cloud constructs | Same policy and operational model across Azure, AWS, on-prem |
| DDoS/WAF breadth | Front Door/Azure WAF, DDoS Protection | F5 advanced WAF, bot defence, and volumetric scrubbing (depending on licence) |

## 4.5 Combined-design limitations

| Limitation | Why it bites | Workaround | Vendor-documented? |
|---|---|---|---|
| Traffic symmetry through NVAs | Azure LB does not guarantee the same NVA for both directions; stateful F5 drops or resets flows | SNAT on F5 (LB design), or GWLB (symmetry without SNAT), or UDR active-passive | **Microsoft-documented** NVA HA patterns |
| GWLB is **network mode only** | Cannot do proxy/L7 ingress (WAF, virtual servers) through GWLB | Use GWLB for inspection only; L7 via App Gateway or F5 public VIP | **F5-documented** |
| GWLB **no East-West** | Cannot inspect spoke-to-spoke traffic through GWLB | Azure Firewall or F5 with UDR for East-West | **Microsoft-documented** |
| BIG-IP HA config sync **requires same availability set** | Availability sets do not span zones → HA pair is confined to one zone/fault domain | Multiple standalone VEs across zones behind LB/GWLB; or GSLB across regions; active-active | **F5-documented** |
| F5 Cloud Failover Extension in maintenance | Long-term feature investment uncertain | Plan for GSLB/DNS-based failover or GWLB scale-out; avoid CFE as the only HA mechanism | **F5 note** (verify support terms) |
| Double TLS termination | Client IP and end-to-end encryption handling get complex | PROXY protocol or XFF; re-encrypt with backend mTLS; preserve SNI | Design choice |
| Support boundary | Microsoft supports Azure fabric; F5 supports BIG-IP config; joint issues can bounce | Document the boundary, keep F5 support contract, use a single incident owner | Contractual |
| Scale/cost of NVA VMs | Throughput capped by VM SKU; licences per instance | Right-size, use autoscale templates, or Distributed Cloud for burst | **F5-documented** |

## 4.6 Lens review — Model B

| Lens | Finding |
|---|---|
| **DNS and naming exposure** | Public by design. The decision that matters is **who is authoritative**: Azure DNS with Front Door/Traffic Manager, or F5 BIG-IP DNS/GSLB. Running both is the classic split-brain failure. If F5 is the edge (B2), the public VIP and certificate make the service discoverable regardless of WAF. Avoid exposing internal hostnames in redirects, error pages, or backend health-check URLs. |
| **Data path** | B1: client → Front Door → App Gateway → BIG-IP → app, with two TLS terminations and a private origin hop. B2: client → BIG-IP public VIP → internal Azure LB → app; Azure edge protection is not in the path. B3: client → F5 global network → CE site → app, so TLS terminates in F5's global estate — a residency question, not just a latency one. B4: transparent inspection, no L7 ingress. |
| **Identity** | Client identity via Entra ID/OIDC or mTLS; if F5 terminates TLS it must forward a trustworthy identity header and strip client-supplied copies. BIG-IP admin via Entra ID federation, private management only. Azure deployment via managed identity. |
| **Blast radius** | B1 concentrates risk in Front Door and App Gateway before traffic reaches F5; B2 makes the F5 pair the outermost failure domain and gives up Azure DDoS/WAF; B3 adds a third-party global control plane; B4 inserts a stateful hop that can black-hole traffic if flow symmetry breaks. F5 HA confined to one availability set is a shared risk across all four. |

**Cloud foundation**

- Hub-and-spoke: F5 sits in a dedicated NVA subnet with UDRs from spoke subnets; GWLB lives in a provider VNet that can be a different subscription/tenant (documented chaining model).
- DNS: GSLB introduces a second DNS authority; decide whether Azure DNS or F5 DNS is authoritative for the app zone, and avoid split-brain.
- Identity: BIG-IP admin access via Entra ID SAML/RADIUS where supported; no local accounts in production; management plane via Bastion/private endpoint only.
- Governance: F5 images and versions are outside Azure Policy; add a separate patching and vulnerability process.

**Security**

| Threat | Control |
|---|---|
| WAF bypass via origin | Lock origin to F5/GWLB; no public app IPs |
| Appliance compromise | Private management, least-privilege admin, signed images, CVE process (F5 advisories) |
| Asymmetric routing | GWLB or SNAT; test failover with long-lived flows |
| Certificate/key sprawl | Central Key Vault, F5 certificate sync, short-lived certs |
| Double inspection blind spots | Define which layer blocks what; avoid conflicting WAF actions |

**Limits**

- Gateway Load Balancer: 100 chained resources per frontend; all Standard LB limits apply; HA-port rules only; private frontend only.
- BIG-IP VE: throughput and connection limits depend on licence and VM SKU; verify the specific VE tier against peak.
- F5 Distributed Cloud: site sizing and node count determine L7 capacity; 3-node sites recommended for production.
- Azure: Standard LB 5,000 backend pool, 1,500 rules; App Gateway 125 instances.

**Cost and operability**

- Cost has four layers: F5 licence (subscription or BYOL + support), Azure VM cost, Azure LB/GWLB data processing, and people. The people cost usually dominates.
- Operability: two release cycles (F5 and Azure), two monitoring systems, two support queues. Budget for it explicitly.
- Failure drills must include F5 failover, GWLB re-chain, and Azure regional failover — separately and together.

## 4.7 Recommendation

**Model A: A1 when F5 must stay and the app is HTTP; A2 if F5 must own private L7 policy. Model B: B1 when F5 must stay and the workload is HTTP; B3 when global anycast and a managed WAAP are wanted; B4 only for transparent inspection.**

Reasoning: in Model A, A1 keeps Azure's WAF and private entry while preserving F5's advanced L7 closest to the app. In Model B, B1 keeps Azure at the internet edge (DDoS, anycast, WAF) while preserving F5. B2 makes F5 the outermost failure domain and gives up Azure edge protection.

**Conditions that would flip it**

- If the principal wants F5 to own all ingress policy for hybrid consistency → A2 / B2.
- If the app spans multiple clouds → B3.
- If the requirement is IPS/firewall insertion rather than L7 → A4 / B4.
- If F5 cannot commit to a supported HA path beyond CFE → reduce F5 to a non-critical tier or retire it.

# Scenario 5 — F5 only (no Azure LB, no App Gateway)

## 5.1 Requirements and assumptions

| # | Requirement | Priority |
|---|---|---|
| R5.1 | F5 is the only load-balancing product | Must |
| R5.2 | No Azure Load Balancer or Application Gateway in the traffic path | Must |
| R5.3 | Multi-region Sydney/Melbourne | Must (B); private equivalent (A) |
| R5.4 | HA within region | Must |
| R5.5 | Accept documented Azure NVA constraints | Must |
| R5.6 | **Model A:** no public IP on the F5 data plane, no public DNS name | Must (A) |
| R5.7 | **Model B:** public entry with WAF/DDoS | Must (B) |

**Assumption:** the principal accepts that Azure's LB SLA no longer applies, and that F5's own HA design becomes the availability guarantee.

## 5.2 Model A — Private-only

### 5.2.1 Options

| Option | How it works | Strengths | Weaknesses | Cost shape | Operational effort | Best fit |
|---|---|---|---|---|---|---|
| **A1. BIG-IP VE internal VIP pair + BIG-IP DNS GSLB** | Active-standby pair with internal VIPs (no public IP), CFE for floating IPs; BIG-IP DNS health-checks private VIPs across regions; private DNS delegates to it | Full F5 control; familiar ops; GSLB across regions; supports non-HTTP; private end to end | HA pair confined by availability-set constraint; CFE maintenance risk; GSLB is DNS-bound; no Azure LB SLA | Licences + VMs | Very high | F5-mandated private estate with strong F5 team |
| **A2. Standalone BIG-IP VE per zone + private DNS** | One or more independent VEs per zone; private DNS/automation selects the VIP; no floating IPs | Zone-spread without pair coupling; simple per-node blast radius | DNS/automation failover; no shared VIP; manual capacity management | Licences + VMs | High | Read-heavy, DNS-tolerant private apps |
| **A3. Distributed Cloud CE site local LB only** | CE site inside the VNet provides local L7/WAAP for private apps; no global anycast frontend | Managed data plane inside the VNet; private origins; WAF/mTLS | No managed private global entry (A4 is the self-managed alternative); per-site scope; subscription cost | CE nodes + subscription | Medium | Private apps that only need local/regional F5 L7 |
| **A4. BIG-IP VE + Azure Route Server anycast /32** | BIG-IP VE pair advertises one private /32 through Route Server (branch-to-branch), and is the reverse proxy; replaces GSLB/DNS failover | Sub-TTL failover; one private IP; no DNS name at all; reuses F5 L7/iRules | Requires F5 dynamic-routing licensing; HA pair constrained by availability set; on-prem steering (AS 12076); self-managed BGP | F5 licences + VMs + Route Server + ER | Very high | F5-only estate with a strict private RTO |

**Disqualified in Model A:** BIG-IP VE public VIP, F5 Distributed Cloud global anycast frontend, BIG-IP DNS public GSLB names. The products are not disqualified — only their public frontends are.

#### Option A1 — BIG-IP VE internal VIP pair + GSLB

```mermaid
flowchart TB
    C["Internal clients"] --> DNS["Private DNS<br/>delegated to BIG-IP DNS"]
    DNS --> VIPS["BIG-IP VE pair<br/>Sydney - internal VIP<br/>active/standby via CFE"]
    DNS --> VIPS2["BIG-IP VE pair<br/>Melbourne - internal VIP"]
    VIPS --> APP1["App tier - Sydney"]
    VIPS2 --> APP2["App tier - Melbourne"]
    APP1 --> DB[("Data tier")]
    APP2 --> DB
```

#### Option A2 — Standalone VEs per zone

```mermaid
flowchart TB
    C["Internal clients"] --> DNS["Private DNS / automation"]
    DNS --> V1["BIG-IP VE - Zone 1<br/>internal VIP"]
    DNS --> V2["BIG-IP VE - Zone 2<br/>internal VIP"]
    DNS --> V3["BIG-IP VE - Zone 3<br/>internal VIP"]
    V1 --> APP["App tier"]
    V2 --> APP
    V3 --> APP
```

#### Option A3 — Distributed Cloud CE site local LB

```mermaid
flowchart TB
    C["Internal clients"] --> CE["F5 Distributed Cloud CE site<br/>local L7/WAAP - no global anycast"]
    CE --> APP["App tier - Azure VNet"]
    APP --> DB[("Data tier")]
```

### 5.2.2 Lens review — Model A

| Lens | Finding |
|---|---|
| **Cloud foundation** | F5 VEs need dedicated subnets, IP forwarding, UDRs; no public IP on data plane; management via private subnet/Bastion. Private DNS zone linked to consumer VNets, Private Resolver for on-prem. |
| **DNS and naming exposure** | Only private names. If BIG-IP DNS is authoritative, its zone must be delegated privately (conditional forwarder), never published publicly. No public CA certificate for the VIP name. |
| **Data path** | Client → private VIP → app. Cross-region traffic needs global peering or ExpressRoute Global Reach; GSLB health checks need network reachability to the remote private VIP. |
| **Identity** | BIG-IP admin via Entra ID federation; app auth via OIDC/mTLS; no shared local accounts. |
| **Limits** | No Azure LB SLA; HA pair same availability set; CFE maintenance; single NIC from Marketplace; no L2/GARP/DSR; throughput capped by VM SKU/licence; Distributed Cloud has no private global entry. A4 adds Route Server limits and a licensing dependency for dynamic routing. |
| **Cost** | F5 licences + VMs + support, doubled for HA; no Azure LB/App Gateway fees; people cost highest. |
| **Blast radius** | A pair failure removes the regional VIP; CFE/API failure blocks failover; GSLB misconfiguration black-holes both regions; private DNS delegation is a single point of failure. |

### 5.2.3 Limitations — Model A

| Limitation | Workaround we propose | F5-documented solution | Status |
|---|---|---|---|
| No private global anycast in F5 XC | Private GSLB/DNS in A1/A2, or BIG-IP + Route Server anycast (A4) | Distributed Cloud global LB is public anycast; private anycast requires the NVA/BGP pattern | **No managed fix; self-managed workaround (A4)** |
| HA pair same availability set | Standalone VEs per zone; GSLB across regions | Config sync requirement documented | **Documented** |
| CFE maintenance mode | Avoid CFE as sole HA; use DNS/GSLB or GWLB scale-out | F5 note | **Verify support terms** |
| Floating IP via API | Monitor CFE convergence; test | CFE documented | **Documented** |
| No L2/GARP/DSR | L3 routing, SNAT, CFE | Azure networking constraint | **Platform limit** |
| Single NIC from Marketplace | Multi-NIC ARM/Terraform; stop VM to attach | F5 documented | **Documented** |
| Private GSLB needs reachability | Global peering/ER between regions | F5 GSLB monitors need network path | **Design** |
| No Azure edge WAF/DDoS | F5 WAAP/DDoS licence; on-prem edge | Commercial | **Commercial** |
| Public cert leaks private name | Internal CA | Industry CT policy | **Design** |

### 5.2.4 Recommendation — Model A

**Recommend A1 if F5-only is mandatory and multi-region private is required; A2 if zone spread matters more than a shared VIP; A3 only for local private L7; A4 when a sub-TTL private RTO outweighs the extra BGP operational burden.**

Reasoning: A1 is the only F5-only design that gives a health-checked private global name without BGP, at the cost of CFE and GSLB complexity. A4 removes the DNS TTL but adds Route Server + BGP automation. A3 avoids global plumbing but does not solve multi-region private entry.

**Conditions that flip it**

- No private GSLB expertise → A3, accepting per-site scope.
- Zone resilience is the priority → A2.
- RTO below the DNS TTL and licensing supports route advertisement → A4; VWAN is not an option.
- The requirement can be met with Azure private App Gateway → Scenario 3 A1 is simpler and cheaper.

## 5.3 Model B — Public internet

**Exposure note:** public VIPs and public DNS names are intentional. Keep the app tier private behind F5; restrict management to a separate private path.

### 5.3.1 Options

| Option | How it works | Strengths | Weaknesses | Cost shape | Operational effort | Best fit |
|---|---|---|---|---|---|---|
| **B1. BIG-IP VE HA pair per region + BIG-IP DNS GSLB** | Active-standby pair with CFE floating public IPs; GSLB health-checks regional VIPs; no Azure LB | Full F5 control; familiar ops; GSLB across regions; supports non-HTTP | HA pair confined by availability-set constraint; CFE maintenance risk; failover via API/route changes; no Azure LB SLA | Licences + VMs + egress | Very high | F5-mandated estate with strong F5 team |
| **B2. Standalone BIG-IP VE per zone + GSLB DNS** | One or more independent VEs per zone; GSLB health checks each; DNS distributes | Zone-spread without floating IPs; no pair coupling; simple per-node blast radius | DNS TTL failover; no shared VIP; clients may cache; capacity management manual | Licences + VMs | High | Read-heavy, DNS-tolerant apps |
| **B3. F5 Distributed Cloud only** | Global anycast + WAAP; CE sites in Azure VNets; origin pools to app directly | Anycast global entry; no GSLB to build; managed control plane; zone-aware CE placement | Another platform; subscription cost; TLS terminates in F5 global network (residency review); Azure-native DDoS still advisable | Subscription + CE nodes + egress | Medium | Global F5-only with least custom plumbing |

#### Option B1 — BIG-IP VE HA pair + GSLB

```mermaid
flowchart TB
    U["Users"] --> DNS["F5 BIG-IP DNS<br/>GSLB health checks"]
    DNS --> VIPS["BIG-IP VE pair<br/>Sydney - active/standby<br/>floating VIP via CFE"]
    DNS --> VIPS2["BIG-IP VE pair<br/>Melbourne - active/standby"]
    VIPS --> APP1["App tier<br/>Australia East"]
    VIPS2 --> APP2["App tier<br/>Australia Southeast"]
    APP1 --> DB[("Data tier")]
    APP2 --> DB
```

#### Option B2 — Standalone VEs per zone + GSLB

```mermaid
flowchart TB
    U["Users"] --> DNS["F5 GSLB / DNS"]
    DNS --> V1["BIG-IP VE<br/>Zone 1"]
    DNS --> V2["BIG-IP VE<br/>Zone 2"]
    DNS --> V3["BIG-IP VE<br/>Zone 3"]
    V1 --> APP["App tier"]
    V2 --> APP
    V3 --> APP
```

#### Option B3 — F5 Distributed Cloud only

```mermaid
flowchart TB
    U["Global users"] --> XC["F5 Distributed Cloud<br/>anycast, WAAP, origin pools"]
    XC --> CE1["CE site<br/>Sydney VNet"]
    XC --> CE2["CE site<br/>Melbourne VNet"]
    CE1 --> APP1["App tier"]
    CE2 --> APP2["App tier"]
    APP1 --> DB[("Data tier")]
    APP2 --> DB
```

## 5.4 Hard limitations of F5-only on Azure

| # | Limitation | Model | Impact | Workaround | Vendor-documented? |
|---|---|---|---|---|---|
| 1 | No Azure LB health probes or SLA | A, B | Availability is entirely F5's design | Build redundant VEs, GSLB health checks, and tested failover | Azure SLA does not cover third-party LB |
| 2 | Floating IP move requires API calls (CFE) | A, B | Failover takes time and depends on control-plane reachability | CFE with monitored routes; test convergence; consider DNS-based failover | **F5-documented**; CFE in maintenance |
| 3 | HA config sync requires **same availability set** | A, B | Pair cannot span zones | Standalone VEs per zone behind GSLB, or accept single-zone pair | **F5-documented** |
| 4 | Single NIC from Marketplace | A, B | One NIC limits network separation and throughput | Multi-NIC via ARM/Terraform; requires stopping the VM | **F5-documented** |
| 5 | No L2 / no GARP / no DSR | A, B | Cannot do classic on-prem failover or direct server return | L3 routing, SNAT, CFE; design around L3 | Azure networking constraint |
| 6 | Throughput capped by VM SKU and licence | A, B | Scale ceiling per appliance | Scale out with GSLB/DNS; larger SKUs; Distributed Cloud for burst | **F5-documented** |
| 7 | Cross-region is DNS-based in A1/A2, B1/B2 | A, B | Failover bounded by TTL | Low TTL, short health intervals, anycast via B3 | F5 GSLB documentation |
| 8 | No Azure WAF/DDoS at edge | A, B | Appliance absorbs attacks or relies on F5 scrubbing | F5 DDoS/WAAP licence; on-prem edge | Commercial |
| 9 | Distributed Cloud global entry is public | A | Cannot serve private-only global | CE-local LB; private GSLB | **Gap** |
| 10 | Two support queues for one outage | A, B | Slow resolution | Contractual clarity; F5 owns appliance, Microsoft owns fabric | Contractual |
| 11 | Cost of idle HA capacity | A, B | 2× (or 3×) appliances per region | Active-active across zones instead of standby pairs | Design choice |

## 5.5 Lens review — Model B

| Lens | Finding |
|---|---|
| **DNS and naming exposure** | Public by design. BIG-IP DNS/GSLB becomes the authoritative public DNS for the service; delegate a dedicated subdomain rather than the corporate apex. Certificate SANs and CT logs publish every public name. If Distributed Cloud is the edge (B3), F5's hostname and certificate are the public identity — plan the custom-domain and CNAME chain deliberately. |
| **Data path** | B1/B2: client → GSLB answer → BIG-IP public VIP in one region → app; no Azure data-plane component, so all inspection and TLS policy is F5's. B3: client → F5 global anycast → CE site in the VNet → app, with TLS terminated in F5's global network. In every variant the app tier should stay private behind the appliance. |
| **Identity** | Client identity via OIDC/mTLS at the BIG-IP; admin identity via Entra ID federation with MFA and no public management interface. There is no Azure resource identity in the data path, so all audit evidence comes from F5 logs — export them to the central SIEM. |
| **Blast radius** | A GSLB misconfiguration can black-hole both regions at once — wider than a regional LB failure. An HA-pair failure removes a regional VIP until CFE moves the floating IP; CFE depends on the Azure control plane. B3 moves the outermost dependency to F5's global platform, which is resilient but outside the organisation's direct control. |

**Cloud foundation**

- Network: F5 VEs need dedicated subnets, UDRs, and IP forwarding enabled on NICs; multi-NIC is mandatory for clean external/internal separation.
- DNS: GSLB becomes the global traffic manager. Delegation, TTLs, and DNSSEC must be designed; avoid dual authority with Azure DNS.
- Identity: BIG-IP admin via Entra ID federation; management access through Bastion only; no public management IP.
- Governance: F5 is invisible to Azure Policy; create a separate image/version baseline and CVE process.

**Security**

| Threat | Control |
|---|---|
| DDoS at edge | F5 DDoS/WAAP licence; upstream scrubbing; Azure DDoS plan still protects the VNet |
| WAF evasion | F5 advanced WAF with positive security; tune per app |
| Appliance CVE | F5 security advisories; patch windows; image pipeline |
| Management plane | Private management subnet, JIT access, MFA via Entra ID |
| Key/cert handling | F5 certificate management + Key Vault; rotate |

**Limits and SLA**

- No Azure LB SLA applies. F5's own SLA is commercial and depends on licence/support tier (**unverified here**).
- GSLB failover is DNS-bound in B1/B2; B3 gives anycast but terminates TLS at F5's global network.
- Azure NVA limits: VM SKU network bandwidth, NIC count, IP forwarding, UDR next-hop; no L2.

**Cost and operability**

- Highest people cost of all five scenarios: F5 specialists, upgrade cycles, GSLB design, certificate operations.
- Licence cost scales with instances and modules; HA doubles or triples it.
- Operability risk: a single misconfigured iRule or GSLB monitor can black-hole a region. Change control must be strong.

## 5.6 Recommendation

**Model A: A1 if F5-only and multi-region private is mandatory; A2 for zone spread; A3 for local private L7. Model B: B3 if F5-only is non-negotiable; B1 only if self-managed appliances inside the VNet are required.**

Reasoning: A1 is the only F5-only private design with a health-checked global name; B3 removes the hardest Azure NVA problems and gives anycast global entry. B1 is viable but concentrates risk in CFE and the HA pair.

**Conditions that would flip it**

- If F5-only is a procurement constraint rather than a technical one → revisit Scenario 4, which keeps F5 but lets Azure own the edge.
- If the app is latency-critical and DNS failover is unacceptable → B3 (public) or no private option.
- If the team cannot support BIG-IP patching and GSLB → do not choose A1/B1.

# Exposure-model matrix

## Recommended path by scenario and model

| Scenario | Model A — private-only | Model B — public internet | What flips the choice |
|---|---|---|---|
| 1. Multi-region Sydney + Melbourne | Regional private App Gateway + private DNS automation (A1); Private Link (A3) for many consumers; **ARS anycast + NVA (A5) for sub-TTL RTO** | Front Door Premium + regional App Gateway WAF (B1) | Protocol (HTTP vs TCP), RTO below DNS TTL, number of consumer VNets, ability to operate BGP |
| 2. Single region, multi-AZ | Zone-redundant private App Gateway (A2) or internal Standard LB (A1), Australia East | Zone-redundant public App Gateway (B2) or Standard LB (B1), Australia East | HTTP vs TCP; AKS; latency pinning |
| 3. Azure only | Private App Gateway + Private Link + private DNS + internal LB (A1); **ARS anycast + NVA (A4)**; APIM internal (A5) as regional alternative | Front Door + App Gateway + Standard LB (B1); global LB for TCP (B3) | Protocol; whether private cross-region failover below the DNS TTL is mandatory; team's BGP capability |
| 4. Azure + F5 | Private App Gateway → F5 internal VIP (A1); Private Link variant (A3); **F5 as ARS anycast NVA (A5)** | Front Door → App Gateway → F5 proxy (B1); F5 XC (B3) | Who owns edge policy; whether F5 must be outermost; F5 dynamic-routing licensing |
| 5. F5 only | BIG-IP VE internal VIP + private GSLB (A1); standalone per zone (A2); **BIG-IP + ARS anycast (A4)** | F5 Distributed Cloud anycast (B3); BIG-IP public VIP + GSLB (B1) | Whether anycast is required; F5 skills, licensing and CFE risk tolerance |

## Options that only work in one model

| Option | Works in | Why |
|---|---|---|
| Front Door (any tier) | **B only** | Public anycast endpoint and public DNS name; Private Link only privatises origins |
| Traffic Manager | **B only** | Public DNS service with internet-originated health probes; no private endpoint type |
| Global Load Balancer | **B only** | Public frontend only; no internal frontend; ILB cannot be a backend |
| Public App Gateway listener | **B only** | Allocates a public IP and public DNS name |
| F5 Distributed Cloud global anycast | **B only** | Global frontend is public by architecture |
| BIG-IP VE public VIP | **B only** | Public IP on the data plane |
| Private App Gateway frontend | **A only** | No public IP; clients must be private |
| Internal Standard LB | **A only** | Private frontend by definition |
| App Gateway Private Link | **A only** | Private endpoint access; can block public inbound |
| AGC private endpoint / internal frontend | **A only** | No public listener |
| Azure Private DNS / Private Resolver | **A only** | Resolves only inside linked VNets / forwarded private networks |
| F5 BIG-IP VE internal VIP | **A only** | No public IP |
| F5 CE-site local LB | **A only** | Local private data plane; no global anycast |
| **ARS anycast /32 + BGP NVA** | **A only** | Private prefix over ER/VPN; no public frontend or DNS name. Virtual WAN BGP does not carry a more-specific /32 to on-premises |
| **APIM internal VNet mode** | **A only** | Private gateway; no public endpoint (unless a public endpoint is separately added) |
| Traffic Manager returning private A records | **Neither** (rejected) | Manual failover, private records resolvable publicly, requires internet DNS path |

## Options that work in both (configuration, not product, changes)

| Product | Model A configuration | Model B configuration |
|---|---|---|
| Application Gateway v2 | Private frontend only + private DNS | Public frontend + WAF + public DNS |
| Standard Load Balancer | Internal, private frontend | Public frontend + public IP |
| App Gateway for Containers | Private endpoint / internal | Public frontend |
| BIG-IP VE | Internal VIP, no public IP | Public VIP or behind Azure edge |
| Private Link | Private endpoint consumers | Private Link origins behind Front Door (origin privacy, not entry privacy) |

# Cross-scenario comparison

> Model-specific entries are marked **(A)** or **(B)**; an unmarked cell holds for both models.

| Criterion | 1 Multi-region | 2 Single-region AZ | 3 Azure only | 4 Azure + F5 | 5 F5 only |
|---|---|---|---|---|---|
| Global anycast | **(B)** Front Door | n/a | **(B)** Front Door / global LB | **(B)** Front Door / F5 XC | **(B)** F5 XC |
| Private global entry | **Managed: none**; **(A)** ARS anycast + NVA | n/a | **Managed: none**; **(A)** ARS anycast + NVA or APIM regional | **Managed: none**; **(A)** ARS anycast + F5 | **Managed: none**; **(A)** BIG-IP + ARS |
| Zone resilience in Sydney | Yes | Yes | Yes | Depends on F5 placement | Only with standalone VEs per zone |
| Zone resilience in Melbourne | **No** | n/a | **No** | **No** | **No** |
| L7/WAF/mTLS | **(B)** Front Door + App Gateway; **(A)** App Gateway only | Yes | Yes | Yes (layered) | Yes (F5) |
| Private origin | **(B)** Premium Private Link; **(A)** private by default | Yes | Yes | Yes | Limited |
| Failover speed | **(B)** Seconds (probe); **(A)** DNS TTL, or BGP convergence with ARS anycast | Seconds (probe) | **(B)** Seconds; **(A)** DNS TTL or BGP | Varies by layer; **(A)** BGP if ARS anycast | DNS TTL; **(A)** BGP if ARS anycast |
| Operational burden | Low–medium **(B)**; medium–high **(A)** | Low | Medium | High | Very high |
| Vendor count | 1 | 1 | 1 | 2 | 1 (F5) |
| Key residual risk | Melbourne single fault domain; **(A)** DNS-bound failover, or BGP automation if ARS anycast | Capacity after zone loss | Managed private global L4: none; ARS anycast is self-managed | Support boundary / symmetry | No Azure LB SLA |

---

# Consolidated risk register

> Option references are `S<scenario>-<model>-<option>`, e.g. `S1-A-A1` = Scenario 1, Model A, option A1.

| # | Risk | Likelihood | Impact | Affected options | Mitigation |
| 1 | Melbourne treated as zone-resilient when it is not | High | High | S1-A, S1-B, S4-A, S4-B, S5-A, S5-B | Document N/A zones; design Melbourne as region-DR or single fault domain |
| 2 | Front Door caching moves sensitive data offshore | Medium | High (compliance) | S1-B-B1, S3-B-B1, S3-B-B4, S4-B-B1 | Disable caching on sensitive routes; review WAF/log residency |
| 3 | DNS TTL failover slower than business RTO | High | High (Model A) | S1-A-A1/A2, S1-B-B2, S3-B-B2, S5-A-A1/A2, S5-B-B1/B2 | Measure; lower TTL; or adopt ARS anycast (S1-A-A5, S3-A-A4, S4-A-A5, S5-A-A4) where the team can own BGP |
| 4 | F5 HA confined to one availability set | High | High | S4-A-A1/A2, S4-B-B1/B2, S5-A-A1, S5-B-B1 | Standalone VEs per zone; GWLB; GSLB; accept and document |
| 5 | SNAT exhaustion on outbound | Medium | Medium | S2-A-A1/A2, S2-B-B1/B2, S3-B-B1 | NAT Gateway; outbound rules; monitor |
| 6 | App Gateway scale-out slower than traffic spike | Medium | Medium | S2-A-A2, S2-B-B2, S3-B-B1 | Pre-scale minimum; autoscale headroom; Accelerated preview where available |
| 7 | Quota shortfall at deployment | Medium | Medium | All | Pre-check vCPU, public IP, App Gateway per-region quota |
| 8 | Double WAF causes false positives / latency | Medium | Medium | S3-B-B1, S4-A-A1, S4-B-B1 | Tune one WAF to detect-only; define ownership |
| 9 | Support boundary dispute during outage | Medium | High | S4-A, S4-B | Contractual clarity; single incident owner; joint runbook |
| 10 | CFE long-term support uncertainty | Medium | High | S4-B-B2, S5-A-A1, S5-B-B1 | Avoid CFE as sole HA; plan GSLB/GWLB alternative |
| 11 | Private DNS automation becomes a new single point of failure | High | High | S1-A-A1/A2, S3-A-A1 | Health-check the automation; run it in a separate fault domain; document a manual switch runbook |
| 12 | Public CA certificate leaks a private service name via CT logs | Medium | High | Any Model A design using a public cert | Use an internal CA; never issue a public SAN for an internal-only name |
| 13 | Private Link approval blocks consumer onboarding | Medium | Medium | S1-A-A3, S3-A-A1, S4-A-A3 | Pre-approve known subscriptions; automate endpoint + DNS provisioning in IaC |
| 14 | Assuming private failover must be DNS-bound | High | High | All Model A multi-region designs | Use ARS anycast + NVA where sub-TTL RTO is required; otherwise accept and document the DNS RTO. Do not promise anycast without the NVA/BGP pattern |
| 15 | Private endpoint pinned to one region | Medium | Medium | S1-A-A3, S3-A-A1, S4-A-A3 | Two endpoints per consumer (one per region) and a DNS switch; test the switch |
| 16 | Self-managed anycast data plane becomes the outage | Medium | High | S1-A-A5, S3-A-A4, S4-A-A5, S5-A-A4 | Active-active NVA pairs, tested draining, health-to-withdrawal automation, both Route Server instances peered, runbooks and game days |
| 17 | Health decoupled from BGP advertisement | High | High | S1-A-A5, S3-A-A4, S4-A-A5, S5-A-A4 | Build health → BGP withdraw automation; keep NVA reverse-proxy health checks; test a hung-backend scenario |
| 18 | On-prem steering does not prefer the nearest region | High | Medium | S1-A-A5, S3-A-A4, S4-A-A5, S5-A-A4 | Configure on-prem local preference/BGP community per circuit; or accept ECMP; test from each site |
| 19 | Virtual WAN chosen for the /32 and it never reaches on-prem | Medium | High | Any A design considering VWAN | Do not use VWAN for this pattern; use Route Server with branch-to-branch; verify with a route lookup on the CE |

---

# Next steps

| # | Action | Owner | By when |
|---|---|---|---|
| 1 | Confirm the exposure model **per service** (Model A private, Model B public) — this is now the first gate | Principal / security | Before option shortlist |
| 2 | Confirm workload protocol (HTTP/HTTPS vs TCP/UDP) and session model | Principal / app owner | Before design sign-off |
| 3 | Confirm whether Melbourne must actively serve production or can be DR-only | Principal | Before design sign-off |
| 4 | Decide private DNS ownership, namespace, and whether split-horizon is required; confirm internal CA policy | Platform / security | Before build |
| 5 | Confirm F5 contractual/skills constraint and support tier | Principal / procurement | Before Scenario 4/5 shortlist |
| 6 | Measure actual Sydney–Melbourne latency and user distribution | Network team | 2 weeks |
| 7 | Validate Australia East zone capacity and App Gateway quota in the target subscription | Platform team | 1 week |
| 8 | Test the private DNS failover automation (or GSLB) against the stated RTO | Architecture | 2 weeks |
| 9 | Run a paper failover for the chosen option, including DNS and health probes | Architecture | 2 weeks |
| 10 | Confirm SLA and support terms for App Gateway for Containers and F5 Distributed Cloud | Procurement | 2 weeks |
| 11 | Decide caching/residency posture for Front Door (Model B only) | Security/compliance | Before build |
| 12 | **If ARS anycast is shortlisted:** build a two-region lab with Route Server, a BGP NVA and an ExpressRoute circuit; prove (a) the /32 reaches the CE, (b) withdrawal moves traffic, (c) on-prem local preference selects the intended region | Network / architecture | 4 weeks |
| 13 | **If ARS anycast is shortlisted:** confirm the NVA vendor's supported BGP/route-advertisement feature and licence tier (F5 or open source) | Procurement / F5 | 2 weeks |
| 14 | Confirm the Route Server limits and the 1,000-route ExpressRoute advertisement ceiling against the target subscription | Platform team | 1 week |

---

# Sources

All checked **2 December 2026** unless stated.

**Microsoft Learn**

1. Azure Load Balancer overview — https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview
2. Global load balancer (cross-region) — https://learn.microsoft.com/en-us/azure/load-balancer/cross-region-overview
3. Azure Load Balancer reliability and SLA conditions — https://learn.microsoft.com/en-us/azure/reliability/reliability-load-balancer
4. Application Gateway overview — https://learn.microsoft.com/en-us/azure/application-gateway/overview
5. Application Gateway v2 overview and SLA table — https://learn.microsoft.com/en-us/azure/application-gateway/overview-v2
6. Application Gateway autoscaling and zone redundancy — https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-autoscaling-zone-redundant
7. Application Gateway v2 reliability (zone behaviour, SLA eligibility) — https://learn.microsoft.com/en-us/azure/reliability/reliability-application-gateway-v2
8. Application Gateway features — https://learn.microsoft.com/en-us/azure/application-gateway/features
9. Application Gateway mutual authentication — https://learn.microsoft.com/en-us/azure/application-gateway/mutual-authentication-overview
10. Application Gateway for Containers overview — https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/overview
11. Azure Front Door overview — https://learn.microsoft.com/en-us/azure/frontdoor/front-door-overview
12. Azure Front Door reliability — https://learn.microsoft.com/en-us/azure/reliability/reliability-front-door
13. Front Door Private Link (origins, regions, no origin mTLS) — https://learn.microsoft.com/en-us/azure/frontdoor/private-link
14. Azure Traffic Manager overview — https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-overview
15. Azure Traffic Manager reliability and 100% DNS SLA — https://learn.microsoft.com/en-us/azure/reliability/reliability-traffic-manager
16. Gateway Load Balancer overview — https://learn.microsoft.com/en-us/azure/load-balancer/gateway-overview
17. Deploy highly available NVAs (symmetry, GWLB East-West limitation) — https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/dmz/nva-ha
18. Azure regions list (Australia East 3 zones; Australia Southeast N/A) — https://learn.microsoft.com/en-us/azure/reliability/availability-zones-region-support
19. Azure subscription and service limits (LB, App Gateway, AGC, Front Door, Traffic Manager) — https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits
20. Azure SLA summary (service-level agreements) — https://azure.microsoft.com/en-us/support/legal/sla/

**F5**

21. F5 BIG-IP VE in Microsoft Azure (index) — https://clouddocs.f5.com/cloud/public/v1/azure_index.html
22. F5 BIG-IP VE with Azure Gateway Load Balancer (network mode only, not proxy) — https://clouddocs.f5.com/cloud/public/v1/azure/Azure_deploy_gwlb.html
23. F5 BIG-IP VE single NIC in Azure — https://clouddocs.f5.com/cloud/public/v1/azure/Azure_singleNIC.html
24. F5 BIG-IP VE multi-NIC in Azure — https://clouddocs.f5.com/cloud/public/v1/azure/Azure_multiNIC.html
25. F5 BIG-IP VE config sync (same availability set requirement) — https://clouddocs.f5.com/cloud/public/v1/azure/Azure_configsync.html
26. F5 Cloud Failover Extension (maintenance note) — https://clouddocs.f5.com/products/extensions/f5-cloud-failover/latest/
27. F5 Distributed Cloud Azure VNet site — https://docs.cloud.f5.com/docs-v2/multi-cloud-network-connect/how-to/site-management/create-azure-site
28. F5 Distributed Cloud CE site concepts and topologies — https://docs.cloud.f5.com/docs-v2/platform/concepts/site
29. F5 Distributed Cloud CE ecosystem support (Azure VNet site, 3-node recommendation) — https://docs.cloud.f5.com/docs-v2/platform/reference/ce-ecosystem-support

**Private-path sources added in revision 2**

30. Application Gateway Private Link (cross-region/subscription/tenant, public inbound blocked, manual DNS, 5-min idle timeout) — https://learn.microsoft.com/en-us/azure/application-gateway/private-link
31. Traffic Manager endpoint types (Azure endpoints require PublicIPAddress; external endpoints are public IP/FQDN) — https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-endpoint-types
32. Azure Private DNS (split-horizon, cross-region zone links) — https://learn.microsoft.com/en-us/azure/dns/private-dns-overview
33. Azure DNS Private Resolver (hybrid resolution, region-scoped) — https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview
34. DNS failover using private resolvers — https://learn.microsoft.com/en-us/azure/dns/tutorial-dns-private-resolver-failover
35. Virtual network peering, including global peering — https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview
36. ExpressRoute Global Reach — https://learn.microsoft.com/en-us/azure/expressroute/expressroute-global-reach
37. Front Door custom domain validation (public CNAME required) — https://learn.microsoft.com/en-us/azure/frontdoor/front-door-custom-domain
38. Azure Private Endpoint overview — https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview

**Private anycast sources added in revision 3**

*First-party Azure capability docs (checked 2 Dec 2026):*

39. Azure Route Server overview (BGP route exchange, route maps, 4,000 routes per peer, 1,000 routes to ExpressRoute with branch-to-branch) — https://learn.microsoft.com/en-us/azure/route-server/overview
40. Azure Route Server support for ExpressRoute and VPN (branch-to-branch route exchange; NVA ↔ gateway) — https://learn.microsoft.com/en-us/azure/route-server/expressroute-vpn-support
41. Azure Route Server FAQ (AS path preserved in Azure; ExpressRoute removes private ASNs and on-prem sees AS 12076; both instances must be peered; one Route Server per VNet; `RouteServerSubnet`; NVA ASN ≠ 65515; cannot peer from a VNet connected to Virtual WAN) — https://learn.microsoft.com/en-us/azure/route-server/route-server-faq
42. Scenario: BGP peering with a virtual hub (NVA routes more specific than the VNet address space are **not** propagated to on-premises; 10,000 routes per hub; 8 BGP peers; 16-bit ASN; loopback peering not supported; page updated 26 Mar 2025) — https://learn.microsoft.com/en-us/azure/virtual-wan/scenario-bgp-peering-hub
43. Configure BGP peering to an NVA in a Virtual WAN hub — https://learn.microsoft.com/en-us/azure/virtual-wan/create-bgp-peering-hub-portal
44. Optimize ExpressRoute routing (AS-path prepend and BGP communities for path selection) — https://learn.microsoft.com/en-us/azure/expressroute/expressroute-optimize-routing

*Community / author reference — not Microsoft product documentation:*

45. "Cross-region private network load balancing in Azure" (options catalogue, includes Options 6b APIM, 7a ARS anycast, 7b VWAN anycast) — https://github.com/adstuart/azure-crossregion-private-lb. Last commit **1 Mar 2024**; created 2021.
46. "Azure Route Server — Anycast multi-region load balancing" — https://github.com/adstuart/azure-routeserver-anycast. Last commit **20 Oct 2022**; README labels the work "proof of value/function only".
47. "Azure Virtual WAN BGP Peering — Anycast multi-region load balancing" — https://github.com/adstuart/azure-vwan-anycast. Last commit **26 Sep 2022**; README says VWAN BGP peering was GA at the time; it predates the 2025 "more-specific routes are not propagated to on-premises" limitation.

**Evidence tier for the anycast pattern:** the *capabilities* (Route Server branch-to-branch, Virtual WAN hub BGP, ExpressRoute path selection) are first-party and documented. The *combined pattern* and its operational automation are a community reference, dated 2021–2024, and are not a Microsoft reference architecture. The paper treats it as an expert-community option with our own production caveats, not as a supported product.

---

# What could not be confirmed

| Item | Status | How to close |
|---|---|---|
| Application Gateway for Containers SLA percentage | **Unverified** — page points to the general SLA, number not captured | Read the current SLA PDF or portal blade before committing |
| F5 Distributed Cloud commercial SLA and pricing | **Unverified** | F5 account team / contract |
| Exact Sydney–Melbourne latency for the principal's users | **Indicative only (10–15 ms)** | Measure from representative client networks |
| Whether Australia Southeast has a published AZ roadmap | **No public plan found** | Ask the Microsoft account team; do not design on an assumption |
| F5 CFE long-term support commitment | **Maintenance note only** | F5 support statement in writing |
| F5 Distributed Cloud availability of Australian regional edges / PoPs | **Not verified for this paper** | F5 regional coverage map / account team |
| Front Door PoP count and exact Australian edge locations | **Not asserted** | Microsoft edge location map |
| Whether App Gateway Accelerated (Preview) is available in Australia East | **Unverified** | Check the preview region list before relying on sub-minute scale-out |
| Maximum Private Link configurations / private endpoints per App Gateway | **Not checked** | Verify current App Gateway limits before a large consumer rollout |
| Private DNS failover convergence in the principal's resolver estate | **Indicative** — depends on TTL and client resolvers | Measure with the actual corporate DNS and VPN/ER clients |
| Whether F5 GSLB can health-check private VIPs across regions in every licence tier | **Unverified** | Confirm with F5 account team and test in a lab |
| Whether Distributed Cloud will offer a private global ingress | **No public roadmap found** | Ask F5; design as if it will not |
| Internal CA policy and whether the organisation can issue certs for `*.internal` names | **Assumed possible** | Confirm with PKI/security team |
| Australian Privacy Principle / SOCI treatment of Front Door edge caching | **Not assessed** — legal question | Legal/compliance review, not an architecture decision |
| Whether Virtual WAN BGP peering is **GA** (the community README says GA; the current Learn page carries no preview banner but also no explicit GA statement) | **Unverified as a formal status** | Ask the Microsoft account team; the operational limitation on more-specific routes is documented regardless |
| Whether an NVA-advertised /32 actually survives the full on-prem path in the principal's ExpressRoute design (MSEE, CE filters, route limits) | **Not tested** | Lab with the real circuits; check the CE routing table for the /32 |
| Whether the principal's on-prem routing can express per-region preference (local preference/community) rather than ECMP | **Unknown** | Network team; this decides whether "nearest region" is achievable |
| F5 BIG-IP VE licence tier required for BGP route advertisement / route health injection | **Unverified** | F5 account team; do not assume the base VE licence includes it |
| Production references for the ARS/NVA anycast pattern (beyond the author's PoC) | **None found** | Ask the author or Microsoft field; treat the pattern as unproven at the principal's scale |
| Behaviour of Route Server during a regional failure with both instances peered | **Documented only at the maintenance-event level** | Failover game day with the actual NVA |
| Whether APIM internal mode meets the principal's latency and scale requirements | **Not assessed** | Load test with the target APIM tier |
| Which current APIM tiers support **internal VNet mode** (inbound private gateway) as opposed to outbound VNet integration | **Not verified** | Check the current APIM VNet documentation before committing; tier support has changed across v1/v2 |

---

*Prepared as a research and writing deliverable. No Azure subscription, resource, or purchase was changed.*
