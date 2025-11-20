# 🦍 HaramPad Whitepaper v1.9 (English)

_EVM-based Ethical Launchpad with Built-in Donation Ecosystem_  
_Last Updated: v1.9_

---

## 0. Document Overview

This document is a narrative-style whitepaper that describes the philosophy, problem recognition, system architecture, donation ecosystem, launch models, revenue structure, security, risk factors, competitive positioning, partnership strategy, and brand philosophy of **HaramPad**, an EVM-based donation-oriented launchpad.

HaramPad is not just a tool for creating tokens. Its goal is to become a platform that **“connects the power of memes to real-world donations and structural trust.”**

> ※ Some of the figures and parameters in this document (e.g., fee percentages, thresholds, etc.) are design drafts as of v1.9 and may be adjusted based on actual implementation, testing, and regulatory developments.

---

## 1. Introduction

The Ethereum ecosystem and other EVM-based chains provide an environment where anyone can easily create tokens, which is considered one of the most powerful elements symbolizing Web3 innovation.

At the same time, however, this low barrier to entry has also become fertile ground for malicious projects such as **honeypots, rugpulls, and tax scams**.

As a result, the term “meme coin” has come to represent not a culture of humor and fun, but a perception of **“a dangerous market where you never know when you’ll get burned again.”**

**HaramPad** starts from that pain point. We began with questions such as:

- Why is there still no safe meme launch standard on EVM?
- Is there a way to structurally connect meme energy to real donations?
- Is it impossible to build a structure where the project team, investors, and charities can all benefit at the same time?

This whitepaper explains HaramPad’s answer to those questions.

---

## 2. Problem Statement

### 2.1 Proliferation of Scam Structures

The EVM-20 token ecosystem suffers from recurring, well-known issues:

- **Honeypot**

  - Buys are possible, but sells are not.
  - Internally, sell/transfer functions are designed to always fail under certain conditions.

- **Rugpull**

  - The developer supplies initial liquidity, then withdraws it at a specific time.
  - At that moment, the token price effectively collapses to zero.

- **Excessive Tax (Tax Scam)**

  - Imposing 90–100% tax on sells.
  - In practice, you can only buy; there is no realistic way to exit.

- **Malicious Privileged Functions**
  - Arbitrary blacklist additions.
  - Blocking transfers from specific wallets.
  - Owner-controlled logic that changes tax/transfer restrictions at will.

Users who cannot read or understand token code are inevitably exposed to these attack patterns.

### 2.2 Breakdown of Trust

Repeated scam structures have led to several outcomes:

- Even honest projects are suspected of being scams.
- The entire meme coin sector suffers from a negative reputation.
- There is a lack of investor protection mechanisms.
- Even donation-themed projects are often dismissed as “good-looking wrappers” over scams.

If this problem is not addressed, the EVM meme ecosystem will struggle to gain sustainable trust over the long term.

---

## 3. Philosophy of HaramPad

HaramPad is not merely a technical project. It is designed along three major philosophical directions.

### 3.1 Safe Meme Ecosystem

Memes should be light and humorous, but their underlying structure must not be.

HaramPad aims to restore the original meme ecosystem as a **“safe experimental space”** by using template-based token contracts that proactively block malicious logic.

### 3.2 Connecting Memes to Meaningful Donations (Meme → Donation)

Tokens created within the HaramPad ecosystem are designed so that a portion of transaction fees is automatically donated via the **DonationRouter**.

- Users simply buy and sell tokens as usual,
- But donations are automatically generated through that activity.

In this way, meme energy becomes more than just speculative price-chasing and is converted into real support for animal protection, environmental causes, and social issues.

### 3.3 Transparency and Structural Trust (Transparency by Design)

- Only vetted contract templates are used.
- Donation flows are 100% on-chain and publicly verifiable.
- Charity verification follows documented procedures.
- Fee structures are described in the whitepaper with clear ranges and models.

**“Trust should be embedded in the structure, not in individuals.”**  
This is the core value HaramPad pursues.

---

## 4. System Overview & Architecture

HaramPad consists of three main modules:

1. **TokenFactory** – Safe token generation engine
2. **Launch Engine** – Presale / Bonding Curve / Hybrid launch models
3. **DonationRouter** – Donation routing with on-chain transparency

### 4.1 TokenFactory: Safe Token Generator

The TokenFactory is the module that creates ERC-20 tokens on EVM-based networks.

- It is designed using vetted libraries such as OpenZeppelin.
- It removes or restricts the following malicious features:

  - Structures where buys are possible but sells are blocked.
  - Blacklist functions that arbitrarily block specific addresses.
  - Post-deployment tax changes that effectively lock users in.

- **Tax Cap Structure**

  - The total fee (donation + project wallet) is capped at **5%**.
  - The default fee is **0.5%**, which project teams can adjust if needed.
  - Only two fee lines are allowed:
    - One for **donations (charity)**.
    - One for the **project wallet (team or ops wallet)**.
  - The sum of these two cannot exceed 5%, and the project wallet fee is capped at **0.5%**.

- **Owner Permission Design**
  - Owner privileges are not completely removed, but are restricted in scope.
  - After deployment, it must be impossible to:
    - Adjust fees beyond the 5% cap.
    - Add further restrictions that block sells/transfers.
    - Arbitrarily add addresses to a blacklist.

Configurable parameters at token creation include:

- Token name, symbol, decimals, total supply.
- Donation fee percentage (a portion of the 5% cap).
- Project wallet fee percentage (up to 0.5%).
- Launch model (Flat Presale / Curve / Hybrid).

A dedicated configuration for **team allocation** is also provided:

- Team allocation can be set up to **10% of total supply**.
- Team tokens are subject to a **default lock-up**, with:
  - **Cliff period**, and
  - **Vesting period**,  
    allowing tokens to be gradually unlocked over time.

Core parameters cannot be changed after deployment, preventing “flip-to-scam” behavior where a legitimate-looking token later turns malicious.

- The **TokenFactory itself can be upgraded**, but
- Each **individual token contract, once deployed, is intended to be immutable** and non-upgradeable.

### 4.2 Launch Engine: Launch Model Module

The Launch Engine selects and applies token sale models that best fit each project’s characteristics.

In the long run, HaramPad aims to support:

- Presale-based models (traditional launchpad style),
- Bonding Curve-based models (Pump.fun-style),
- Hybrid models that combine these approaches.

However, HaramPad will **not launch with all models at once**.

- In v1, **a single launch model will be applied first**, and
- Then additional models will be introduced gradually based on platform stability and community feedback.

For Bonding Curve-style launches, HaramPad does **not** rely on traditional LP (liquidity pool) management with LP tokens.

- Rather than “adding liquidity, locking LP, then withdrawing LP,”
- It uses a Pump.fun-style structure where price is formed automatically along a curve based on supply and demand.
- As a result, HaramPad **does not hold or control LP tokens**, and cannot perform conventional rugpulls via LP withdrawal.

### 4.3 DonationRouter: Donation Routing System

The DonationRouter is the module that best reflects the identity of HaramPad.

- During trading or token sales, a portion of the fees is automatically sent to the designated charity address.
- Donation percentages are fixed in the smart contract and cannot be altered arbitrarily.
- Donation flows are recorded on-chain for full transparency.

**Ownership of the DonationRouter is held by the HaramPad platform.**

- If a charity engages in abuse, fraud, or clear deception of users, HaramPad may **suspend fee flows to that charity or, if necessary, confiscate the funds**.
- In v1, the DonationRouter will be implemented in a relatively simple form. In future versions:
  - Multisig,
  - DAO-based governance, and
  - Timelocks  
    will be used to design a more robust **upgrade and ownership-transfer** mechanism, which will be detailed in a separate governance document.

Platform revenue and donation flows are designed as entirely separate paths.

### 4.4 End-to-End Flow Summary

1. A project team visits HaramPad and starts token creation.
2. The TokenFactory deploys an ERC-20 token using vetted templates.
3. The team selects a launch model (e.g., the v1 model in use).
4. Users buy tokens through the HaramPad UI.
5. On each transaction, fees are distributed among:
   - DonationRouter (charities),
   - Project wallet (up to 0.5%),
   - Platform fees (initial bootstrap + perpetual 0.01%).
6. Donation details are visible both on-chain and via the HaramPad dashboard.

---

## 5. Key Features

### 5.1 Template-Based Safe Token Creation

- Proactive blocking of malicious code patterns.
- Even non-expert developers can create safer tokens.
- From an investor’s perspective, templates provide a baseline of trust.

### 5.2 Automatic Static & Runtime Checks (Planned)

- Automatic contract structure checks at deployment.
- If abnormal functions or suspicious settings are detected, a warning flag is displayed.
- In the long term, integration with third-party external audits is planned.

In future versions, static analysis rules, runtime monitoring criteria, and example flow diagrams will be documented and published as separate technical materials.

### 5.3 Automated Donation Structure

Users do not make separate donations. They simply trade tokens as usual.

The DonationRouter handles donation logic automatically, and both the donation address and fee percentages are publicly visible on-chain.

---

## 6. Donation Ecosystem

The HaramPad donation ecosystem uses a **3-Tier Hybrid Verification Model**.

### 6.1 Verification Model Overview & Application Process

In the Web3 environment, potential donation recipients include:

- Traditional NGOs/NPOs,
- Local and grassroots organizations,
- Pseudonymous DAOs and communities,
- Individual benefactors.

HaramPad **openly accepts applications** from potential donation recipients. Applicants submit a simple **application package (off-chain documents + on-chain data)**, and the HaramPad team assigns them to Tier 1–3 based on that information.

The exact application procedure (forms, review times, required documentation) will be published in a separate guide and interface when the platform goes live.

### 6.2 Tier 1: Verified Charity

- Registered non-profit organizations,
- Animal protection groups under international organizations,
- Entities with formal accounting and activity reporting structures.

HaramPad reviews international-standard documentation (certificate of incorporation, financial statements, activity reports, etc.) to determine Tier 1 status.

**Pros:**

- Highest level of trust,
- Clear usage of donated funds and reporting structures.

**Cons:**

- May have relatively low Web3 readiness.

### 6.3 Tier 2: Semi-Verified Group

- Local shelters, small animal groups, social enterprises, etc.,
- Legally established entities without international-level recognition.

Tier 2 status is also based on formal registration documents and activity records.

**Pros:**

- Often highly active on the ground,
- Fast delivery from donation to on-site activities.

**Cons:**

- Uncertainty regarding long-term sustainability,
- Harder to manage transparency compared to Tier 1.

### 6.4 Tier 3: Pseudonymous Group / Individual

- DAOs, anonymous communities, and individual benefactors whose activity is primarily on-chain,
- May lack a legal entity but are evaluated based on on-chain activity, past donations, and community reputation.

Example criteria for registration:

- Wallet signature proving control of the address,
- Public disclosure of donation purpose and usage plans,
- A minimum level of on-chain activity,
- Verified donation history via DonationRouter.

Tier 3 explicitly includes **individual benefactors**. For example, influencers, creators, and community leaders can register their own wallets as donation recipients, similar to “personal donation” models.

HaramPad also supports a concept of **Temporary Charity Wallets**:

- Projects that have not yet finalized a charity can register a temporary wallet as the donation destination.
- This temporary wallet is a mid-level wallet managed by HaramPad, where donation fees are accumulated.
- Once a charity is officially selected, the accumulated balance in the temporary wallet is transferred in a single batch to the designated charity.

**Pros:**

- Accommodates both Web3 anonymity norms and personal donation culture,
- Allows flexible, community-driven donation experiments.

**Cons:**

- No legal liability for some recipients,
- Risk of inactivity or loss of contact  
  → To mitigate this, HaramPad operates tiering, monitoring, and downgrade/removal processes.

### 6.5 Tiers, Tax Caps, and Trust Scores

- **Tiers are assigned by HaramPad.**
- For Tier 1 and 2, documentation and accounting standards similar to international benchmarks are used as references.
- Tiers function as **trust scores** that help investors evaluate donation recipients.
- In some cases, the maximum donation fee allowed (within the 5% cap) may differ by tier, but this is purely an informational signal to users—not a mechanism for guaranteeing returns.

### 6.6 Monitoring and Adjustments

- Donation flows and activity records are regularly reviewed.
- Inactive or non-transparent entities may be warned, downgraded, or removed.
- Such decisions are shared transparently via on-chain logs and public announcements.

More detailed criteria for tier downgrade and removal, and step-by-step warning processes, will be formalized and published as the charity onboarding program matures.

---

## 7. Launch Model Architecture

### 7.1 Design Principles

While HaramPad aims to support multiple launch models in the long term, the initial version (v1) will **prioritize a single launch model** and then expand gradually based on stability and feedback.

- v1: One primary model (e.g., Bonding Curve-based or Presale-based, decided by internal roadmap),
- v2 and onward: Additional models (Presale / Bonding Curve / Hybrid) introduced step-by-step.

Which model is used first in v1 will be announced separately after comprehensive testing (testnet), UX evaluations, and market analysis.

### 7.2 Presale-Centric Model

This is a traditional launchpad model, similar to Binance Launchpad and Pinksale-style presales.

**Pros:**

- Easy for investors to understand (fixed price, rounds, allocations, etc.),
- Improved price predictability,
- Donation and revenue structures are easier to specify in advance.

**Cons:**

- Weaker meme/viral dynamics,
- Less “game-like” than Curve models, which may reduce community hype.

In a Presale:

- The team can allocate up to **10% of total supply** to team tokens, subject to Lock-up + Vesting.
- If the Soft Cap or Hard Cap is not reached, funds are refunded to investors after deducting the platform fee disclosed in advance.

### 7.3 Bonding Curve-Centric Model

This model uses a **Bonding Curve**, where price follows a mathematical function of supply. Pump.fun is a representative example.

HaramPad uses a structure in which price and liquidity are formed automatically along the curve, rather than via traditional LP tokens. This reduces the possibility of rugpulls via LP withdrawal.

**Pros:**

- Immediate price changes on each trade → highly “game-like,”
- Even small participants can influence price formation,
- Naturally fits meme coin FOMO and viral dynamics.

**Cons:**

- Extremely high volatility,
- Potential fairness issues between early and late entrants,
- Curve mathematics may be difficult for newcomers.

Concrete Bonding Curve formulas (e.g., x·y = k-type or variants), along with initial price, slope, and supply examples, will be fully documented in separate technical papers and simulation reports.

### 7.4 Hybrid Model Direction

HaramPad is exploring Hybrid models that combine the strengths of Presale and Curve structures.

Examples:

- Start with a Presale phase (for stable initial fundraising), then switch to Curve after certain conditions are met.
- Use a tiered Presale until a set price level, then apply the Curve to subsequent demand.

HaramPad’s stance is clear:

- **Early participants, who bear higher risk, should have the potential for higher rewards.**
- Therefore, HaramPad does not aim to artificially equalize “price fairness” between Presale buyers and Curve participants.
- Instead, Soft Cap/Hard Cap parameters and donation/fee structures are disclosed in advance so that participants clearly understand the model.

Hybrid models are seen as mid-to-long-term features:

- Rather than launching Hybrid from day one,
- HaramPad will first stabilize a single model (Presale or Curve) in v1,
- Then introduce Hybrids based on testnet results and community feedback.

### 7.5 Selection Criteria & Future Updates

The order and method of introducing launch models will be determined based on:

- Community feedback and, later, DAO voting (when implemented),
- Testnet results and simulations,
- Market conditions (bull/bear cycles, risk appetite, etc.),
- Compatibility with the donation architecture,
- Performance and metrics of the v1 model in production.

HaramPad is not a platform that “launches everything at once.” It aims to **stabilize one core model first, then expand**.

---

## 8. Revenue & Sustainability Model

### 8.1 Design Principles

HaramPad’s revenue design follows the principle: **“Light to enter, robust to operate.”**

- Projects should be able to enter the platform with minimal burden.
- The platform needs a stable, long-term revenue source.
- Donation flows must remain transparent and structurally separate from platform revenue.

### 8.2 Free Basic Listing

- Token creation and basic project listing are free.
- Anyone can experiment with token launches.
- The intention is to lower entry barriers to grow the ecosystem.

### 8.3 Premium Profiles & Extended Features

Projects that want to increase credibility or visibility can pay for optional upgrades:

Examples:

- High-quality logo/banners and visual profiles,
- Extended description sections,
- Verified Badges,
- Multiple links (website, social, whitepaper, etc.),
- Priority in search results and feature sections.

This is a blend of Web2 profile upgrades and Web3-style KYC/SAFU concepts.

### 8.4 Advertising Inventory

As a traffic-based platform, HaramPad offers Web3-focused ad inventory:

- Top-of-page banners,
- Featured project sections,
- Footer text ads,
- Category-based recommendation sections (e.g., animal charity projects).

Projects can select products that match their stage and budget. Details on ad types, placements, and pricing ranges will be provided in a dedicated product guide after launch.

### 8.5 Fee Structure Architecture

#### 8.5.1 Project Fee Configuration

Each project team (token creator) can configure:

- **Donation fee**, and
- **Project wallet fee**.

The **combined cap** for these two is **5%**.

- Donation fees can be set up to 5%.
- The project wallet fee has its own cap of **0.5%**.
- This configuration is fixed at token creation and cannot be changed in a way that exceeds the cap after deployment.
- The 5% cap applies only to **donation + project wallet**; the **platform’s 0.01% perpetual fee** is **separate** from this cap.

#### 8.5.2 Platform Revenue: Initial Threshold + Perpetual 0.01%

HaramPad’s revenue structure has two layers:

1. **Initial Bootstrap Revenue** per project (up to a $500 threshold),
2. **Perpetual Operating Revenue** (0.01% of each transaction).

Specifically:

- On each transaction:
  - The project-defined **donation + project wallet fees** (up to 5% total) are applied, and
  - Separately, **0.01% of the transaction value** is collected as a continuous operating fee for the platform.
- For each project, until HaramPad’s cumulative revenue from that project reaches **$500**, some or all of the configured donation/project fees may be temporarily routed to the platform as a form of “entry fee” or infrastructure cost recovery.
- Once the platform has collected **$500** from a given project:
  - All future donation and project wallet fees are routed fully and directly to the charity and project wallet as configured.
  - From that point onward, the platform only collects the **0.01% perpetual fee** on each transaction.

In summary:

- “Donation + project wallet” combined fee ≤ 5% (set by the project),
- Platform:
  - Collects up to **$500** per project as initial bootstrap revenue,
  - Then only takes **0.01% of each transaction** indefinitely.

This structure allows HaramPad to:

- **Recover infrastructure costs early**, and
- Maintain a **low, sustainable rate (0.01%)** over the long term,
- Without excessively encroaching on donation flows or project revenue.

#### 8.5.3 Presale Example

In a Presale:

- The total raised amount is distributed among:
  - Platform’s initial revenue (up to the $500 threshold),
  - Team allocation (up to 10%, Lock-up + Vesting),
  - Liquidity/Curve funding,
  - Donation fees (when transactions occur).
- If the Soft Cap is not reached, HaramPad’s policy is to refund investors after deducting only pre-disclosed platform fees.
- During the Presale phase, each transaction still includes:
  - Project-defined fee structure, and
  - The platform’s 0.01% perpetual fee.

#### 8.5.4 Bonding Curve Example

For Bonding Curve trades:

- On each buy/sell, the fee is split among:
  - **Donation**: as configured by the project (subject to the 5% cap, including project wallet),
  - **Project wallet**: up to 0.5%.
- The platform collects up to $500 of bootstrap revenue per project via the above fee structure, then takes only a **0.01% perpetual fee** per transaction thereafter.

### 8.6 Separation from DonationRouter

HaramPad strictly separates **platform revenue** from **donation flows**:

- DonationRouter is a dedicated donation line.
- Platform revenue goes into a separate pool.
- The two can be clearly distinguished on-chain.

### 8.7 Sustainability Strategy

- Multiple revenue sources (ads + premium features + initial bootstrap fees + 0.01% perpetual fee) reduce dependency on any single stream.
- Donation-focused branding strengthens community loyalty.
- Over time, HaramPad may share a portion of its revenue with the DAO/community.

Whether the platform will issue its own token, and the associated tokenomics, will be detailed in a future token design document if and when such a token is introduced.

---

## 9. Security & Smart Contract Design

### 9.1 Core Security Principles

- Use vetted libraries (e.g., OpenZeppelin).
- Block known malicious patterns at the template level.

### 9.2 Prohibited / Restricted Features

- Arbitrary blacklist additions,
- Functions that block trading/selling outright,
- Logic that allows extreme post-deployment tax changes,
- Hidden admin-only privileged functions.

### 9.3 Upgrade Policy

- Individual token contracts are intended to be **immutable** after deployment.
- Upgrades, if needed, occur at the **platform module level**, such as the TokenFactory:
  - New versions of the Factory can be deployed.
  - New projects can opt to use the updated Factory.
- For platform-level contracts like the DonationRouter:
  - v1 starts from a simple architecture.
  - Over time, HaramPad will document and implement explicit upgrade policies using multisig, DAO governance, and timelocks.

If Proxy patterns are used, HaramPad’s guiding principle is to prevent any upgrade that would unilaterally harm token holders.

### 9.4 Audit Roadmap

- External security audits will be introduced in stages.
- Audit reports will be published to the extent possible.

The prioritization of which contracts to audit first, when to conduct those audits, and potential audit firms will be announced as development progresses.

---

## 10. Risk Factors

### 10.1 Market Volatility

Crypto markets are inherently volatile. No structure can fully eliminate price swings.

### 10.2 Charity Activity Risk

Some charities may cease operations or operate in ways that diverge from expectations.

To mitigate this:

- HaramPad uses tiering, monitoring, and downgrade/removal processes.
- If necessary, HaramPad can pause fee distributions to problematic charities via the DonationRouter.

### 10.3 Smart Contract Risk

- Templates reduce the chance of malicious contract logic.
- But chain-level risks, new attack vectors, and yet-unknown vulnerabilities may still exist.

### 10.4 Bonding Curve Risk

- Extreme price volatility,
- Potential for late entrants to suffer substantial losses,
- Difficulty for newcomers to understand the mechanics.

To mitigate this, HaramPad considers Soft Caps, curve constraints, and educational materials explaining the risks.

### 10.5 Phishing, Impersonation & Frontend Risk

Even with secure on-chain structures, there are off-chain and frontend risks:

- Phishing sites impersonating HaramPad,
- Clone launchpads copying URLs,
- Malicious links circulated via unofficial community channels.

To mitigate this:

- Official domains and links will be clearly announced.
- Only official project links will be displayed on the platform.
- Regular warnings about phishing and impersonation will be shared with the community.

In addition, HaramPad plans to:

- Introduce “Official Verification Badges” for signed contracts,
- Provide UX-level cues that help users distinguish between real and fake interfaces.

These enhancements will be rolled out in future UI/UX updates.

### 10.6 Limits of Investor Education

HaramPad provides whitepapers, guides, and documentation, but cannot guarantee that every participant will read and fully understand them.

Therefore:

- A separate **Beginner Guide / FAQ / Risk Summary** will be provided.
- HaramPad clearly states that it cannot take responsibility for investments made without understanding the risks.

The detailed structure and content of beginner guides and FAQs will be published as separate documents and pages at the time of platform launch.

---

## 11. Competitive Landscape

### 11.1 Pump.fun (Solana)

- Solana-based, Curve-centric meme launch platform.
- Fast and fun, but with limited safeguards against scam tokens.

**HaramPad Differentiation:**  
EVM-based + integrated donation architecture + template-based security.

### 11.2 Pinksale (EVM)

- Traditional presale launchpad.
- Offers many features but lacks a coherent philosophy that could be called a “safe meme launch standard.”

**HaramPad Differentiation:**  
DonationRouter, scam-preventive templates, and a combined focus on memes, donations, and security.

### 11.3 Other Platforms (Unicrypt, Gempad, PumpPortal, etc.)

- Offer token locks and certain launch functions.
- Useful features, but very few platforms pursue a **charity-centric integrated ecosystem**.

In the future, HaramPad will provide a comparative table (supported chains, launch models, donation features, security templates, etc.) to visualize its positioning relative to other platforms.

---

## 12. Scenario Example

### Scenario: “Project A Launches via HaramPad”

1. Team A visits HaramPad and opens the token creation page.
2. They create a secure ERC-20 token via the TokenFactory.
3. They select an animal protection NGO (Tier 1) as the charity, or set a Temporary Charity Wallet if the final recipient is not yet decided.
4. They choose the v1 launch model (e.g., Bonding Curve).
5. Early participation begins based on Presale or Curve settings, and the team allocates up to 10% of total supply as team tokens under a Lock-up + Vesting schedule.
6. On every transaction:
   - The configured donation fee (up to 5%),
   - The project wallet fee (up to 0.5%),
   - And the platform’s 0.01% perpetual fee  
     all apply simultaneously.
7. Once the platform’s cumulative revenue from Project A reaches $500, all further donation and project wallet fees go entirely to the charity and project wallet as configured, and the platform continues to receive only 0.01% per transaction.
8. The community can monitor:
   - Cumulative donations,
   - Team vesting status,
   - Trading volume and curve position  
     via the HaramPad dashboard.
9. At an appropriate time, Team A transfers the balance from the Temporary Charity Wallet to the final charity and shares this on-chain proof with the community to build trust.
10. Project A grows its brand as a combination of memes and real-world impact, and HaramPad uses Project A as a flagship case to onboard future projects.

---

## 13. Partnership & Charity Roadmap

### 13.1 Initial Focus: Animal Protection

HaramPad initially focuses on **animal protection organizations**, aligning with the symbolism of Harambe and the origins of the project.

### 13.2 Future Categories

- Environmental protection,
- Child and youth welfare,
- Global disaster relief,
- Medical and public health NGOs.

Each category will be incrementally added according to the tier system.

### 13.3 Partnership Strategy

- Start with a small set of highly trusted organizations.
- Later, allow the community (via voting) to propose and add new charities.
- Consider joint campaigns with charities (e.g., allocating an extra x% of fees to a specific cause for a limited time).

Details of these partnerships will be announced separately.

---

## 14. Governance & DAO Direction

HaramPad will initially be designed and operated under the leadership of its development team, but in the long term it envisions:

- A token-holder-based DAO,
- With on-chain voting over:
  - Priority launch models,
  - Addition/removal of donation recipients,
  - Fee parameter ranges (within legal boundaries),
  - Redistribution of part of the platform’s revenue to the community.

In addition:

- The upgradeability and ownership of the DonationRouter and other core platform contracts may gradually transition from the team to the DAO via governance proposals.

HaramPad will also consider:

- Donation-related regulations,
- Restrictions on sending funds to sanctioned entities,
- AML/KYC requirements,

to minimize legal and regulatory risk when onboarding charities and partners.

Details on DAO token structure, voting mechanics, and proposal requirements will be published in a separate governance document when DAO functionality is introduced.

---

## 15. Brand Manifesto

> “Even if we start with laughter, the end must carry meaning.”

The HaramPad and Harambergine ecosystem actively uses the lightness and humor of memes, but always aims for **donations and real-world impact** as the final destination.

### 15.1 Three Declarations

1. **We convert meme power into positive impact.**

   - We avoid projects that end as pure price speculation.
   - We aim to channel community energy into donations.

2. **We embed trust in structure.**

   - Not in individuals or marketing slogans,
   - But in code, templates, and on-chain records.

3. **We may look playful, but our purpose is serious.**
   - We refuse to turn Harambe—an iconic and symbolic figure—into yet another disposable meme.
   - Instead, we design an ecosystem structure to ensure “this never happens again.”

Future versions of this whitepaper will feature Harambergine as a flagship case within the HaramPad ecosystem, illustrating actual donation flows and brand storytelling in more detail.

---

## 16. Glossary

- **Honeypot**: Scam structure where buys are possible but sells are blocked.
- **Rugpull**: Action of withdrawing liquidity to collapse the token price.
- **Bonding Curve**: Pricing structure based on a mathematical function of supply.
- **Presale**: Token sale conducted under specific conditions before listing.
- **DAO**: Decentralized Autonomous Organization.
- **DonationRouter**: Module that automatically routes a portion of transaction fees to charities.
- **Tier 1/2/3**: Levels of verification and trust assigned to donation recipients.
- **Cliff**: Minimum lock-up period before any team tokens are unlocked.
- **Vesting**: Mechanism where tokens unlock gradually over a set period.
- **Temporary Charity Wallet**: Mid-level wallet managed by HaramPad until a final charity is designated.
- **Bootstrap Revenue**: The first $500 in platform revenue collected from each project to cover initial infrastructure costs.
- **Perpetual Fee**: The 0.01% fee on each transaction used as a long-term operating revenue source.

---

## 17. Conclusion

HaramPad is an attempt to address the recurring scam structures of the EVM ecosystem not through “regulation” but through **structural design**.

By combining:

- Safe contract templates,
- Transparent donation routing,
- Flexible launch models,
- Donation-centered fee structures,
- A hybrid verification model,
- Team allocation caps (10%) with Lock-up/Vesting,
- Project fee caps (total 5%, project wallet up to 0.5%),
- A revenue model where only 0.01% of each transaction is taken perpetually after an initial $500 bootstrap phase,

HaramPad aims to propose a new standard where meme coins once again become **“markets you can participate in with a smile.”**

This whitepaper represents v1.9 of that journey. It will continue to evolve based on implementation, testing, community feedback, and changes in regulatory and market environments.

---

## 18. Legal & Investment Disclaimer

This whitepaper describes the philosophy, structure, and design direction of the HaramPad project. It does **not** constitute a securities offering, investment solicitation, fundraising, or any analogous legal action in any jurisdiction.

1. **Not an Investment Recommendation**

   - This document is for informational purposes only and does not recommend or guarantee the purchase, sale, or participation in any token, project, or platform.
   - The structures and figures described herein are examples for conceptual understanding and must not be used as the sole basis for investment decisions.

2. **No Guarantee of Profit, Price, or Listing**

   - The price, liquidity, listing status, and donation volume of HaramPad and related tokens are highly dependent on market conditions, regulations, and community participation.
   - The team provides no guarantee of profits, capital preservation, minimum returns, or listing timelines.

3. **Legal, Regulatory & Tax Responsibility**

   - Each user is responsible for understanding the laws, regulations, sanctions, and tax rules that apply in their jurisdiction.
   - HaramPad does not assume responsibility for users’ legal or tax obligations.
   - In some regions, participation in cryptocurrencies or donation-oriented launchpads may be restricted or prohibited. Users bear full responsibility for any violations of such regulations.

4. **Subject to Change**

   - The designs, figures, roadmaps, and partnership plans in this document are subject to change without prior notice due to development progress, security reviews, regulatory changes, and community feedback.
   - The team will make reasonable efforts to reflect updates, but is not obligated to update this document in real time.

5. **Importance of Risk Awareness**
   - Cryptocurrencies, DeFi, meme coins, and Bonding Curve-based assets inherently involve high volatility and loss risk.
   - Before participating, users should carefully assess their financial situation and risk tolerance, and consult independent legal, tax, and investment professionals when necessary.
