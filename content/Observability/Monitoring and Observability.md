
Site Reliability Engineer

## 📊 The Three Core Reliability Metrics

The metrics form a hierarchy of measurement, objective, and agreement:

|**Term**|**Role**|**Definition**|**Example**|
|---|---|---|---|
|**SLI (Service Level Indicator)**|**The Measurement** (Raw Data)|A concrete, quantifiable metric that shows the service's performance.|**Uptime %**, successful requests / total requests, 95th percentile latency.|
|**SLO (Service Level Objective)**|**The Target** (Engineering Goal)|The internal goal for the SLI over a specific time window. This is set **slightly higher** than the SLA as a safety buffer.|**99.99%** of API requests must succeed over a rolling 30-day period.|
|**SLA (Service Level Agreement)**|**The Contract** (Business Promise)|The formal, often **legally binding** agreement with the customer. It defines the consequences (like financial service credits) if the SLO target is breached.|A contract guaranteeing **99.95%** monthly uptime, or the customer gets compensation.|

---

## 💰 The Error Budget

The Error Budget is a direct operational mechanism derived from the SLO.1

- **Definition:** The maximum amount of **unreliability** (failure or downtime) that is acceptable within the SLO period.
    
- **Formula:** $100\% - \text{SLO}$
    
    - _Example:_ A 99.99% SLO leaves an error budget of 2$0.01\%$, which translates to about **4.32 minutes of allowed downtime** in a 30-day month.3
        
- **Use Case:** It acts as the **currency of risk**. If an engineering team wants to perform a risky change (like a required maintenance update causing 2 minutes of downtime), they must "spend" that time from the remaining Error Budget. If the budget is depleted, all non-essential changes are frozen, and the team focuses only on stability to prevent an SLA breach.
    

---

## ⏱️ Time Windows (Compliance Period)

The time window over which SLO/SLI is calculated is called the **Compliance Period**:

- **Calendar Periods (Monthly/Yearly):** These are fixed to the calendar (e.g., the last day of the month). They are most often used for the **SLA** because they align with customer billing and reporting.
    
- **Rolling Periods (e.g., 30-Day):** This is the **SRE standard** for setting SLOs. The window is _always_ moving (the last 30 consecutive days). This forces continuous accountability; a failure today will penalize the error budget for the next 30 days, creating immediate pressure for stability.