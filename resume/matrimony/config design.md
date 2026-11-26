Here is a comprehensive, structured guide to help you explain this project in an interview. We will break this down using the **STAR Method (Situation, Task, Action, Result)** so you can tell a clear, compelling story that highlights your 3.5 years of backend experience.

---

# Interview Prep Guide: Config-Driven Experimentation Platform

## 1. The Elevator Pitch (Keep it to 60 seconds)

**When the interviewer asks:** *"Tell me about this config-driven platform you built."*

**Your Answer:**

> "In my previous role, I architected a config-driven pricing and experimentation platform. Before this, every time the growth team wanted to test a new price or offer for a specific group of users, it required backend code changes and deployments.
> I built an engine that decoupled this. It allowed the product team to define user cohorts—like users with a specific salary bracket, or users who clicked the 'buy' button but dropped off—and dynamically assign different pricing variants to them via an admin panel. This completely eliminated engineering bottlenecks for marketing campaigns and directly drove a 50% increase in paid conversions."

---

## 2. The Problem (Situation & Task)

**Explain *why* this was a hard problem to solve:**

* **Static Pricing:** Pricing and packages were tightly coupled with the code.
* **Missed Revenue:** We noticed that different user segments had different purchasing power (e.g., Salary 50k-1L vs 10k-20k) and different intents (e.g., users who uploaded a photo had higher intent). We couldn't dynamically target them.
* **Engineering Bottleneck:** Running A/B tests on pricing required dev effort for every single experiment.
* **The Goal:** Build a system to maximize PC-Paid (Paid Conversion) and LTV (Life Time Value) by enabling dynamic, zero-code experiments based on both backend attributes (salary, religion, app version) and frontend behavior (tapped 'buy' button).

---

## 3. The Architecture (Action - Core Implementation)

This is where you show your backend engineering skills. Explain the data modeling and the architecture.

### Data & Entity Modeling

Explain that you designed a highly modular entity structure.

```mermaid
erDiagram
    CAMPAIGN_CONFIG ||--o{ CAMPAIGN : configures
    CAMPAIGN_CONFIG ||--o{ COHORT : targets
    CAMPAIGN ||--o{ VARIANT : has
    VARIANT ||--|| PACKAGE_GROUP : assigns
    VARIANT ||--|| OFFER_GROUP : assigns
    VARIANT ||--|| CREATIVES : displays
    
    PACKAGE_GROUP ||--o{ PACKAGE : contains
    OFFER_GROUP ||--o{ OFFER : contains

```

**Talking Points:**

* **Cohorts:** We evaluated cohorts using a mix of backend attributes (State, Religion, Salary, Days since creation) and frontend behaviors (screen views, button taps).
* **Campaigns & Variants:** A campaign targets a cohort. Using **Growthbook** (or a custom hashing function), the campaign splits users into variants (e.g., Control, Variant A, Variant B).
* **Dynamic Entities:** Instead of hardcoding prices, a Variant serves specific `Package_Groups` (Max amount, actual amount, number of unlocks) and `Offer_Groups` (Flat discounts like -₹100, or extra unlocks like +2 contacts).

---

## 4. The System Flow (Action - API Execution)

When the interviewer asks: *"How does the API actually work when a user opens the app?"*

Walk them through the `v1/packages/` API flow.

```mermaid
stateDiagram-v2
    direction TB
    
    req: 1. User Requests /packages
    filter: 2. Filter Active Campaigns (by Location/Active Status)
    eval: 3. Evaluate Cohorts
    variant: 4. Resolve Variant (Growthbook)
    entities: 5. Resolve Entities (Packages, Offers, Banners)
    max: 6. Conflict Resolution (Maximize Offer)
    return: 7. Return Final Payload to App
    
    [*] --> req
    req --> filter
    filter --> eval
    eval --> variant : Match Found
    eval --> fallback : No Match
    variant --> entities
    entities --> max
    max --> return
    fallback --> return : Return Default Packages
    return --> [*]

```

**Step-by-Step Explanation for the Interviewer:**

1. **Request Entry:** The user opens the payment screen. The client calls `v1/packages/` passing their user ID and location.
2. **Campaign Filtering:** The server fetches all active campaigns for that specific location.
3. **Cohort Evaluation:** The engine checks user properties (e.g., "Is user D2?", "Do they have a photo?", "What is their salary?") against the cohort definitions of the active campaigns.
4. **Variant Assignment:** If the user falls into a cohort, we ping Growthbook (or use our internal variant distributor) to figure out which bucket they are in (e.g., 50% Control, 50% Variant A).
5. **Entity Resolution:** Based on the variant, we fetch the overridden `Package_Group`, `Offer_Group`, and `Banner` from the registry.
6. **Conflict Resolution (Crucial Step):** *Mention this to look like a senior engineer.* "If a user qualified for multiple campaigns, I built a conflict resolution step to **maximize the benefit** for the user (or prioritize the business logic) so they only see the best applicable offer."
7. **Response:** The user sees a personalized payment screen.

---

## 5. Challenges & Trade-offs (How to sound like a Senior)

Interviewers love knowing what went wrong or what was difficult. Use these based on your context:

* **Challenge 1: High Latency during Cohort Evaluation.**
* *How you solved it:* "Evaluating 10+ cohorts on the fly for every API call was slow. I optimized this by caching user attributes (like religion, salary) in Redis and evaluating static cohorts asynchronously, only computing real-time frontend behavior at runtime."


* **Challenge 2: Experiment Conflicts.**
* *How you solved it:* "What if a user falls into a 'High Salary' cohort and a 'Has Photo' cohort? We had to implement a priority mapping or 'maximize offer' logic to ensure the user gets the best conversion path without the app breaking."


* **Challenge 3: Dynamic Descriptions.**
* *How you solved it:* "The PMs wanted the UI descriptions (e.g., 'Unlock 8 contacts') to update automatically if the A/B test changed the unlock count. I made the descriptions derivative, injecting the dynamic unlock variable into the string at runtime rather than storing static strings."



---

## 6. The Result (Impact)

Always close your answer with the business impact.

> "Because the product and growth teams could now run experiments via a dashboard—testing lower prices for Tier 3 cities or extra unlocks for highly active users—we were able to find the optimal price points quickly. **This directly led to a 50% increase in our conversion rate**, and saved the engineering team dozens of hours a week since we no longer had to write code for marketing campaigns."

---

## 7. Anticipated Interviewer Questions

**Q: How did you ensure the A/B test was scientifically valid? (No cross-contamination)**
*Answer:* "We tied the user ID to the variant assignment strictly via Growthbook/hashing. Even if the user logged out and logged back in, the hash function guaranteed they remained in the exact same variant, ensuring our analytics data wasn't polluted."

**Q: Where did you store the campaign configurations?**
*Answer:* "We stored the configuration in a relational database (MySQL) because the structure (Campaigns -> Variants -> Packages) was highly relational. We serialized the dynamic parts (like custom offers) into JSON payload columns to give us flexibility when PMs wanted to add new types of benefits."