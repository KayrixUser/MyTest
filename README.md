# Copilot Integration with Power BI – C2S Demo

**Estimated duration – 5 to 7 minutes**

---

## 1. Introduction

Hi everyone,

I just wanted to take a few minutes today to show you how we can use Copilot within Power BI and some of the practical use cases that could be helpful for our C2S reporting.

Let me share my screen real quick.

As we know, we have a lot of information available within our dashboards, and sometimes it takes a little time to navigate through different pages, understand the metrics, and find the information we are looking for.

This is where Copilot can be helpful.

There are two main scenarios I wanted to demonstrate today.

- **From an end-user perspective** – How we can use Copilot to quickly understand and analyze information within our existing dashboards.
- **From a report developer's perspective** – How we can use Copilot to assist with report development, creating visuals, and exploring existing data.

Let me start with the end-user experience.

---

## 2. Power BI Service – End-User Experience

*Open the C2S report in Power BI Service.*

As you can see on my screen, this is our existing C2S dashboard within Power BI Service.

On the top right-hand side, we have the Copilot option.

Once I click on it, it opens a pane where we can interact with the report using simple, everyday language.

The good thing about this is that users don't necessarily need to understand the underlying database, table relationships, or DAX calculations to start asking questions.

### Demo 1 – Dashboard Summary

Let's say I am a user or a member of leadership, and I want a quick overview of what this dashboard is telling me without individually reviewing every visual.

I can simply ask Copilot.

**Prompt**

> Summarize the current report page in three simple bullet points and highlight the key observations.

*Wait for Copilot to generate the response.*

As you can see, Copilot can provide a written summary of the information available on the report page.

This could be particularly helpful when we are preparing for meetings, reviewing dashboard information, or looking for a quick business summary.

### Demo 2 – Asking Specific Business Questions

Now, instead of asking for a general summary, let's ask a more specific business question.

*Navigate to Risk Score Summary and display Server Risk Trending.*

**Prompt**

> What is the highest SAP risk score for the most recent export date? Include the export date and the corresponding SAP ID or IDs.

*Review the response and compare it against the existing matrix.*

Here, we are asking Copilot a specific question about our existing data.

We can also ask follow-up questions without having to manually navigate through multiple visuals.

For example,

> How has the risk score for SAP ID [insert SAP ID] changed between the two most recent export dates with available scores?

This could help users quickly identify changes and determine where they might want to investigate further.

### Another Practical Example – ATO Dashboard

One of the examples I tested earlier was on our ATO Overview Dashboard.

I wanted to understand how many SAPs had an expired ATO.

During that test, the result was 249 expired ATOs out of 2,075 total SAPs, which matched the existing dashboard at that time.

That is a good example of how we can use Copilot and validate the response against an existing report.

### Benefits for End Users

- Quickly summarize dashboard information.
- Ask business questions using natural language.
- Identify trends and unusual changes.
- Reduce the time spent navigating through different report pages.
- Assist with preparing leadership briefings and meeting summaries.
- Reduce dependency on the reporting team for some routine questions.

---

## 3. Power BI Desktop – Report Developer Experience

*Switch to Power BI Desktop.*

Now, let me show you the other side of Copilot, which I think is particularly interesting from a report development perspective.

Here, I have our C2S report open in Power BI Desktop.

For this demonstration, I am using our existing C2S semantic model, which contains the data, relationships, and calculations behind the report.

I am working in a separate demo copy of the report, so I can explore these capabilities without publishing changes to our production dashboard.

Traditionally, when we receive a new reporting requirement, we have to identify the appropriate tables and columns, select the visual types, configure the aggregations, and build the report layout.

Copilot can help us accelerate some of those initial development activities.

Let me demonstrate that with a practical example using our existing C2S data.

---

## 4. Live Demo – Creating a SAP Risk Explorer Page

Let's assume we receive a new requirement from leadership.

They want to understand which SAPs have experienced the highest risk scores and how those scores have changed over time across different businesses.

Normally, we would start building these visuals manually.

Let's see how Copilot can help us get started.

*Open the Copilot pane in Power BI Desktop.*

### Prompt – Create a New Report Page

> Create a new page titled SAP Risk Explorer using only HistoricalSapScoreView.
>
> 1. A horizontal clustered bar chart showing the top 10 SAP_ID_RTN by maximum Sap_Score, sorted highest to lowest.
>
> 2. A line chart showing maximum Sap_Score by Export_Date, with Business as the legend. Use individual export dates in chronological order.

*Wait for Copilot to generate the page.*

As you can see, Copilot has generated a new report page using our existing data model.

It has created the visuals based on the requirements we provided in plain English.

Let's take a look at what it generated.

### Visual 1 – SAP Risk Score Comparison

On the left-hand side, we have a bar chart comparing SAPs based on their maximum risk scores within the selected date range.

This helps us identify SAPs that have experienced higher risk scores during that period.

One thing to keep in mind is that these represent historical peak scores.

If our requirement is to identify SAPs with the highest current risk scores, we would need to specifically use the latest available export date.

That distinction is important when interpreting the results.

### Visual 2 – Historical Risk Score Trending

On the right-hand side, we have a line chart showing the maximum risk score over time for each business.

This allows us to visually compare how the highest recorded scores have changed across different reporting periods.

We can use this to identify significant increases, decreases, or unexpected changes that may require further investigation.

### Visual 3 – Interactive Analysis

*Select an individual SAP from the bar chart after confirming the interaction works.*

Now, let's say I am interested in one particular SAP.

When I select that SAP, we can use Power BI's interactive filtering capabilities to examine its historical risk trend.

This helps us answer questions such as,

- Was this a temporary spike?
- Has the risk score remained consistently high?
- Has the risk score improved over time?
- When did the significant change occur?

I think this is where the practical value comes in.

We can quickly go from a business requirement to an interactive report prototype using our existing data.

We can then refine the visuals, validate the calculations, and apply our standard C2S formatting.

---

## 5. Additional Use Cases for Our Team

Apart from generating report pages, there are several other areas where Copilot could potentially help us.

### Report Development

- Creating initial report pages and prototypes.
- Suggesting appropriate visualizations.
- Adding or modifying existing visuals.
- Exploring available fields within the semantic model.
- Helping developers understand unfamiliar datasets.

### Data Analysis

- Comparing risk scores across businesses.
- Identifying historical trends.
- Reviewing changes between reporting periods.
- Identifying areas that require further investigation.
- Exploring potential data inconsistencies.

### DAX and Technical Assistance

From a developer's perspective, Copilot can also assist with DAX-related activities where those capabilities are enabled.

For example,

- Generating initial DAX queries.
- Explaining existing DAX calculations.
- Suggesting calculation approaches.
- Generating descriptions for existing measures.
- Assisting with data validation and troubleshooting.

These are areas where we could potentially reduce some of the repetitive development effort.

### Leadership and Reporting

- Preparing executive summaries.
- Highlighting important changes in dashboard metrics.
- Assisting with weekly or monthly reporting.
- Providing an initial summary before risk review meetings.

---

## 6. Limitations and Observations

Now, although Copilot provides some useful capabilities, I also wanted to highlight a few limitations that I observed during my testing.

### 1. Accuracy and Business Logic

Copilot does not automatically understand all of our internal business rules.

For example, when I initially asked Copilot to calculate SAP counts, it selected a different aggregation than the one used in our existing dashboard.

Once I provided the correct existing measure and filter conditions, I was able to reconcile the result with the dashboard.

So, providing the correct business context is very important.

### 2. Formatting and Design

Copilot can generate report pages and visuals.

However, when it comes to specific color combinations, conditional formatting, alignment, spacing, and our standard C2S dashboard design, there are limitations.

We still need to manually refine those items within Power BI Desktop.

### 3. Complex Prompts and Errors

During my testing, I also encountered some unexpected errors while generating report pages.

In some cases, Copilot returned the following message.

> An unexpected error occurred while interpreting the request. Please try again or simplify your request.

I also experienced situations where the same prompt worked during one attempt and failed during another.

So, there is still some inconsistency in the experience.

### 4. Slicer and Filter Limitations

I also tested creating an SAP ID slicer through Copilot.

Copilot encountered a unique-value validation error while attempting to create the slicer.

However, I was able to create the slicer manually in Power BI Desktop using the existing field.

This is another example of where manual intervention may still be required.

### 5. Generated Results Need Validation

Another example is when we ask Copilot to generate a Top 10 visual.

Even if Copilot indicates that it created a Top 10 chart, we still need to verify the actual filter settings, aggregation, and tied values.

Similarly, the maximum historical risk score and the latest available risk score are two different business metrics.

We need to make sure Copilot is answering the question we actually intended to ask.

### 6. Feature Availability

Some advanced features, such as Prep Data for AI and Verified Answers, were unavailable to me during testing.

We would need to confirm the availability and access requirements for those capabilities within our environment.

---

## 7. How Can We Make Copilot More Useful?

Based on my testing, I think there are a few things we can do from our side to improve the overall Copilot experience.

### 1. Improve Our Semantic Model

- Use meaningful table and column names.
- Add descriptions to important measures.
- Maintain consistent naming conventions.
- Review unnecessary or duplicate fields.
- Maintain accurate relationships between tables.

The better our data model is organized, the easier it becomes for Copilot to interpret our reporting requirements.

### 2. Create Standard Business Measures

We could identify frequently requested business metrics and create standardized, validated measures for them.

For example,

- Total Active SAPs
- Latest SAP Risk Score
- Previous SAP Risk Score
- Risk Score Change
- High-Risk SAP Count
- Expired ATO Count
- Upcoming ATO Expirations
- Overdue POA&Ms

This would help reduce ambiguity and improve consistency across reports and Copilot-generated responses.

### 3. Create a Standard Prompt Library

We could maintain a small collection of tested and validated Copilot prompts for our dashboards.

For example,

- Dashboard summary prompts.
- Risk trend analysis prompts.
- Leadership reporting prompts.
- Data validation prompts.
- Report development prompts.

This could help both developers and end users get more consistent results without having to create new prompts every time.

### 4. Validate Before Publishing

Any Copilot-generated report or calculation should go through our normal development and validation process.

We should continue to verify,

- Data accuracy.
- Business rules.
- Filters and aggregations.
- Report interactions.
- Security and access permissions.
- Dashboard formatting standards.

### 5. Maintain Data Security

We should continue to follow our existing organizational policies for data handling, security, and approved AI usage.

We should only use approved environments and data that we are authorized to process through Copilot.

---

## 8. Overall Recommendation

Based on what I have tested so far, I see Copilot as a useful productivity tool for both our end users and our development team.

From an end-user perspective, it can help people find information faster and interact with dashboards more easily.

From a developer perspective, it can help accelerate initial report development, data exploration, and some of the repetitive activities that we perform regularly.

I would recommend that we start with a few well-defined use cases within C2S, validate the results, and gradually expand the capabilities as we become more comfortable with them.

There is also an opportunity for us to improve our existing semantic models so that they are better prepared for AI-assisted reporting.

Ultimately, I think the biggest benefit is the potential to spend less time building the initial report and more time understanding the data, validating the results, and delivering meaningful business insights.

Copilot can assist us throughout that process, while we continue to own the accuracy and quality of the final deliverable.

---

## 9. Closing

So, that is a quick overview of what I have explored so far with Copilot in Power BI.

I think there are some good opportunities here, particularly around self-service reporting, report development, and risk analysis.

I would also be interested in hearing if there are any other use cases or reporting scenarios that the team would like me to explore further.

Thank you.

Does anyone have any questions or suggestions?



emphasize during the presentation is this:
One of the opportunities I see here is that as we improve our semantic models and standardize our business measures, we are also making our dashboards more AI-ready. That could benefit both our traditional reporting and our future AI capabilities.

That is a particularly valuable observation to share as a senior BI analyst because it connects your Copilot demonstration with the longer-term improvement of the team's reporting architecture.
