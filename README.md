# **UK and Global Health System Performance (2018 to 2024)** 

#### Author:          Aftab Ahmad
#### Project:         DataDNA November 2026 Data Analysis Challenge
#### Date:            23 Decmber, 2026
#### Tools:           Power BI | Power Query | DAX | Data Modelling
#### Contact:         aftabajk@gmail.com

|---|:---|
####  | Author:       |     Aftab Ahmad |
####  | Project:      |     DataDNA November 2026 Data Analysis Challenge |
####  | Date:         |     23 Decmber, 2026 |
####  | Tools:        |     Power BI | Power Query | DAX | Data Modelling |
####  |Contact:       |     aftabajk@gmail.com |

------

## **``Project Overview``**:
When healthcare systems face a global crisis, recovery is rarely uniform. Hospital capacity may stabilise while emergency departments remain under pressure, elective waiting times continue to rise, and workforce wellbeing deteriorates.

Understanding these interconnected challenges requires more than monitoring individual performance indicators. It requires a comprehensive assessment of how different components of healthcare systems respond, recover, and evolve.
As part of the DataDNA November 2026 Data Analysis Challenge, I developed an interactive Power BI analytical report covering **32 countries and 212 fictional health-system regions between 2018 and 2024.**

The project was guided by a central question:

**How did health systems absorb the pandemic shock, which systems recovered, and what do longer-term workforce and disease trends reveal about future resilience?**

------

## **``2. Business Context and Strategic Objectives``**:
Assuming the role of a Health System Performance Analyst within an International Policy Unit, my responsibility was to provide the board with an evidence-based assessment to support strategic discussions around healthcare funding, operational resilience, workforce sustainability, and public health priorities.

The challenge was not simply to identify changes in performance but to understand where pressures emerged, how long they persisted, and which areas required further strategic attention.

The analysis focused on five key business questions:
-   How severe was the pandemic shock across acute-care services?
-   Which countries demonstrated stronger elective-care recovery?
-   How did UK healthcare spending compare with EU member countries?
-   What relationship existed between workforce vacancies and staff burnout?
-   What do long-term disease trends indicate across regions and income groups?
-   
------

## **``3. Data Architecture and Analytical Methodology``**:
I developed a relational star-schema model comprising three dimension tables and two fact tables, integrating quarterly health-performance observations with annual workforce survey data.
The model enabled consistent analysis across countries, WHO regions, income groups, and pandemic phases while preserving the original analytical grain of each dataset.

To maintain analytical integrity, I applied several methodological principles:

-   **Appropriate aggregation:** Used averages rather than sums for headline rates, shares, and indices.
-   **Benchmarking:** Developed dedicated DAX measures to compare the UK directly with EU member countries.
-   **Trend quantification:** Applied LINESTX() to estimate annual disease trends and cross-checked results using endpoint calculations.
-   **Recovery assessment:** Established consistent pre-pandemic baseline thresholds to evaluate recovery.
-   **Data modelling:** Maintained separate observation frequencies to avoid misleading comparisons between quarterly performance and annual workforce indicators.

These principles ensured that the analysis moved beyond descriptive visualisation towards structured, measurable, and contextually meaningful insights.

------

## **``4. Key Findings and Strategic Insights``**:

### **4.1 Pandemic Shock: Capacity Recovered, but Emergency Services Lagged**

![Pandemic Shock in Acute Care](images/2_Pandemic_Shock.jpg)

ICU occupancy increased from 72.3% before the pandemic to 81.8% during the acute phase, representing a 9.5 percentage-point increase.
Occupancy peaked at 84.4% in Q1 2021 before returning to within one percentage point of its pre-pandemic baseline by Q1 2023.
Emergency department performance, however, followed a different trajectory. After reaching 83.5% in Q2 2020, four-hour performance declined over nine consecutive quarters, reaching 64.6% in Q3 2022, approximately 16.5 percentage points below its pre-pandemic average.
Excess mortality also outlasted the ICU surge. It peaked at 31.7 per 100,000 people in Q1 2021 and declined to 5.9 by Q4 2024, remaining above its pre-pandemic baseline.

**Strategic implication:** The stabilisation of critical-care capacity alone is insufficient to demonstrate system-wide recovery. Emergency services, patient flow, operational capacity, and health outcomes require independent monitoring.

### **4.2 Elective Care: Recovery Was Uneven Across Countries**:

![Elective Backlog](images/3_Elective_Backlog.jpg)
Average elective waiting times increased from **9.0 weeks in 2019 to 17.0 weeks in 2021**, approximately 1.88 times their original level.
By the second half of 2022, the pooled waiting-time level across Sweden, Norway, Denmark, Finland, and Germany had returned to approximately 107% of its 2019 baseline.

The UK demonstrated a contrasting recovery pattern. In 2024, its elective waiting time remained:
-   **1.99 times** its own 2019 baseline.
-   **1.35 times** the EU-member average.

These findings demonstrate that exposure to a common global disruption does not necessarily produce similar recovery trajectories.

**Strategic implication:** Historical baselines and international benchmarking can help identify persistent service gaps and inform further investigation into recovery practices.

### **4.3 Healthcare Spending: A Persistent UK-EU Gap**:

![Health Spending](images/4_Health_Spending.jpg)

Average healthcare expenditure per person revealed a consistent difference between the UK and EU member countries.

| Indicator |Spending per person|
|---|---:|
| UK average| $4,781 |
| EU-member average | $5,537 |
| Spending gap | $756 |
| UK spending relative to EU | 86% |

The UK remained at approximately 86% of EU-member spending across every year and pandemic phase, indicating that the difference was persistent rather than limited to the pandemic period.
However, expenditure alone does not establish healthcare efficiency or explain differences in service outcomes.

**Strategic implication:** Financial benchmarking should be evaluated alongside workforce availability, service accessibility, waiting times, and health outcomes before drawing conclusions about resource adequacy or efficiency.

### **4.4 Workforce Under Strain: Capacity and Wellbeing Are Interconnected**:

![Work Force Strain](images/5_Work_Force Strain.jpg)
Workforce pressure intensified during the pandemic, with both the overall burnout index and vacancy rate reaching their highest levels in 2022.

| Peak indicator in 2022 | Overall | UK |
|---|---:|---:|
| Burnout index| 72.3 | 174.1 |
| Vacancy rate | 11.1% | 16.7% |

Across the reporting period, UK vacancies averaged 12.9%, compared with 7.8% across EU member countries. Furthermore, between 2022 and 2024, UK burnout declined by only 4.3 points, compared with 8.8 points among other high-income countries.

The analysis identified a positive correlation of r = 0.58 between vacancy rates and burnout, suggesting an association between workforce availability and staff wellbeing, although causation cannot be established.

**Strategic implication:** Workforce planning should integrate recruitment, retention, staffing capacity, and employee wellbeing rather than treating them as independent operational challenges.

### **4.5 Long-Term Disease Trends: Pressure Beyond the Pandemic**:

![Long Disease](images/6_Long_Disease.jpg)
While pandemic-related indicators showed varying degrees of recovery, longer-term disease trends highlighted additional challenges for future healthcare planning.

Across the countries represented in the dataset:

-   Cardiovascular disease increased by approximately 0.15 percentage points annually.
-   Diabetes increased by approximately 0.12 percentage points annually.

South-East Asia recorded the steepest trends for both indicators. However, this regional result represents India only within the dataset and cannot be generalised to the entire region.

Recorded cancer incidence revealed contrasting patterns across income groups. High-income countries experienced an annual increase of 3.88 cases per 100,000 people, while low-income countries recorded a decline of 1.41 cases. Lower recorded incidence, however, does not necessarily indicate a lower disease burden. Differences in screening, diagnostic capacity, and disease registration must also be considered.

**Strategic implication:** Long-term healthcare planning should balance immediate operational recovery with preventive healthcare, disease surveillance, and diagnostic infrastructure.

------

## **``5. From Data to Decision-Making``**:

The final Power BI report transforms multidimensional healthcare data into an integrated decision-support solution for the International Policy Unit board.

Rather than presenting isolated performance indicators, the report connects acute-care disruption, elective-care recovery, healthcare expenditure, workforce sustainability, and long-term disease trends within a unified analytical framework.

Through interactive visualisations, historical baselines, international benchmarking, and quantified trend analysis, the report enables stakeholders to:

-   Identify persistent performance gaps and emerging risks.
-   Distinguish short-term recovery from long-term system resilience.
-   Benchmark healthcare performance across countries and comparison groups.
-   Identify areas requiring further investigation and strategic attention.
-   Support evidence-informed discussions around resource allocation, workforce planning, and public health priorities.

The report moves beyond descriptive reporting by connecting analytical findings with their strategic implications, while acknowledging the limitations of the underlying synthetic data.

------

## **``6. Strategic Recommendations``**:
Based on the evidence within the simulated scenario, the following priorities emerge for board-level consideration:

| **Strategic priority** |**Recommended action**|
|---|:---|
| Emergency care resilience | Strengthen patient flow, discharge processes, staffing, and operational capacity. |
| Elective-care recovery | Establish measurable recovery targets and investigate international benchmarking practices. |
| Workforce sustainability | Integrate vacancy monitoring, recruitment, retention, and staff wellbeing. |
| Financial resource allocation | Evaluate expenditure alongside service performance and health outcomes. |
| Disease surveillance | Strengthen patient flow, discharge processes, staffing, and operational capacity. |
| System-wide resilience | Adopt a balanced performance framework covering operational, financial, workforce, and population health indicators. |

These recommendations represent strategic implications for the simulated scenario and require real-world validation before informing actual policy decisions.

------

## **``7. Analytical Limitations and Ethical Responsibility``**:
Responsible data storytelling requires communicating not only what the evidence reveals but also what it cannot establish.

This analysis acknowledges several important limitations:

- **Synthetic data:** All performance, workforce, and spending figures are simulated and do not represent the actual performance of the countries named.
- **Association versus causation:** The relationship between vacancies and burnout is partly influenced by shared time trends. Spending correlations with outcomes are based on only 11 systems.
- **Regional representation:** Region-weighted averages and limited country representation restrict the generalisability of certain comparisons.
- **Disease measurement:** Recorded incidence may reflect differences in diagnostic and reporting capacity rather than actual disease burden.
- **Responsible benchmarking:** Comparisons are intended to identify performance patterns and opportunities for investigation, not to negatively label individual healthcare systems.

These considerations are essential to maintaining analytical credibility and preventing misleading interpretations.

------

## **``8. Conclusion``**:
The central finding of this project is that health system recovery is not a single event, a single metric, or a uniform process.

Critical-care capacity can stabilise while emergency services remain under pressure. Elective-care recovery can differ substantially across countries. Workforce challenges can persist beyond the acute phase, while chronic disease trends create additional demands on future healthcare resources.

By integrating relational data modelling, DAX, statistical trend analysis, international benchmarking, and interactive Power BI visualisations, I developed an analytical report that connects operational performance with broader strategic priorities. Beyond its technical implementation, this project reinforced a fundamental principle of data analytics:

**The true value of data storytelling lies not in presenting numbers, but in transforming evidence into meaningful insights, communicating uncertainty responsibly, and enabling better-informed decisions.**

Thank you for taking the time to read my analysis report on Bharat Herald a legacy newspaer.

I would greatly appreciate your feedback and suggestions regarding this analysis report. Your input is invaluable in helping me refine and improve my work. Please feel free to share your thoughts by emailing me at **aftabajk@gmail.com** or connecting with me on [LinkedIn](https://www.linkedin.com/in/aftab-ahmad-data-analyst/)


_**Project attribution:** DataDNA November 2026 Data Analysis Challenge. All healthcare performance, workforce, spending, and fictional regional values are synthetic and intended for analytical learning and portfolio demonstration._

