
# EFX_24™ MACRO INTELLIGENCE
# TECHNICAL ARCHITECTURE AND IMPLEMENTATION PLAN

Version: 1.0
Status: Proposed Architecture — Awaiting Review
Repository: EFX24/efx24-macro-intelligence
Primary objective: Build a free or near-zero-cost global macroeconomic research and educational workstation.

---

## 1. ARCHITECTURAL OBJECTIVE

This document defines how EFX_24™ Macro Intelligence
will be implemented as a functioning research and
educational application.

The system must support:

- Weekly global macroeconomic research.
- Sunday intelligence report preparation.
- Economic calendar preparation for the coming week.
- Historical economic-data analysis.
- Central-bank and monetary-policy research.
- Currency and cross-currency analysis.
- Bond and yield analysis.
- Gold, silver and commodity research.
- Educational explanations and curriculum integration.
- Historical weekly report archiving.
- Personal learning progression.
- Smartphone and tablet access.

The system must not depend on expensive subscriptions
for its essential operation.

Free official sources and free service tiers should
be prioritised.

Any feature that requires an external account,
API key, paid subscription or additional service
must be identified before implementation.

---

## 2. DESIGN PRINCIPLES

The architecture must follow these principles:

1. Cost efficiency.
2. Source transparency.
3. Data accuracy and traceability.
4. No fabricated economic observations.
5. No fabricated consensus forecasts.
6. Historical data preservation.
7. Clear separation of public and private information.
8. Responsive smartphone and tablet design.
9. Maintainable and understandable code.
10. Progressive implementation and testing.

The application must never present an unverified
observation as confirmed information.

---

## 3. PROPOSED TECHNOLOGY STACK

The following technologies are proposed.
Their suitability and availability must be verified
during implementation.

### A. Source-code repository

GitHub.

Purpose:

- Store application source code.
- Store documentation.
- Maintain version history.
- Track development.
- Preserve research templates.
- Manage application updates.

The existing public repository is:

EFX24/efx24-macro-intelligence

All information committed to this repository
must be treated as publicly accessible.

Personal learning records, credentials,
private notes and sensitive information
must not be committed to the public repository.

### B. Application hosting

GitHub Pages.

Proposed purpose:

- Host the public web application.
- Provide HTTPS access.
- Serve the application on mobile devices.
- Support the installable PWA architecture
  where browser requirements are satisfied.

GitHub Pages is primarily static hosting.

It must not be treated as a complete backend,
database or autonomous research engine.

### C. Application development

Preferred starting technologies:

- HTML5.
- CSS3.
- JavaScript.
- JSON.
- Markdown.

Python may be used for data processing,
research calculations and report generation
where the execution environment supports it.

Use the simplest maintainable technology
that achieves the required functionality.

Avoid unnecessary frameworks and complexity.

### D. Data processing

JavaScript and/or Python.

Responsibilities:

- Retrieve supported economic datasets.
- Validate numerical observations.
- Calculate percentage changes.
- Compare historical observations.
- Process economic-calendar information.
- Generate structured report sections.
- Prepare data visualisations.

Calculations must be reproducible.

### E. Historical data storage

Initial storage options:

- Version-controlled Markdown files.
- JSON datasets.
- CSV historical observations.
- Archived weekly reports.

The archive must preserve earlier reports
rather than overwrite them.

For larger datasets, evaluate an appropriate
database before implementation.

### F. Private learning records

The public application must not expose
personal learning information.

Possible implementation options:

1. Local browser storage for an initial
   single-device learning record.
2. An authenticated cloud database for
   cross-device synchronisation.
3. A separate private repository or storage
   service where appropriate.

Supabase or another suitable free-tier service
may be evaluated for authentication and
cloud synchronisation.

Do not assume a free tier is unlimited.

Verify current limits, privacy controls,
authentication requirements and storage
quotas before selecting a provider.

Never expose database service-role keys,
private tokens or credentials in frontend code.

---

## 4. APPLICATION ARCHITECTURE

The application should be organised into
the following logical layers.

### Layer 1: Presentation

Responsible for the user interface.

Sections:

- Global Macro Dashboard.
- Weekly Intelligence Report.
- Economic Calendar.
- Country and Currency Profiles.
- Central Bank Intelligence.
- Bond Market Intelligence.
- Gold and Silver Research.
- Commodity Research.
- Educational Curriculum.
- Learning Progress.
- Historical Research Archive.
- Sources and Methodology.

### Layer 2: Research and Analysis

Responsible for interpreting verified information.

Functions:

- Previous-week review.
- Country-by-country assessment.
- Currency comparisons.
- Monetary-policy analysis.
- Economic surprise analysis.
- Historical comparisons.
- Upcoming-event analysis.
- Educational explanations.

Analytical interpretations must remain
distinguishable from verified observations.

### Layer 3: Data Acquisition

Responsible for retrieving information
from approved sources.

Priority:

1. Official statistical agencies.
2. Central banks.
3. Government departments.
4. International institutions.
5. Recognised commodity and market-data sources.
6. Reputable news organisations.

Data retrieval must respect the source's
access conditions and usage restrictions.

### Layer 4: Validation

Responsible for checking:

- Country.
- Indicator.
- Reporting period.
- Publication date.
- Units.
- Actual value.
- Previous value.
- Revised value.
- Forecast source.
- Retrieval timestamp.
- Source URL.

Invalid or incomplete observations must
be flagged rather than silently accepted.

### Layer 5: Storage and Archive

Responsible for preserving:

- Historical reports.
- Economic observations.
- Source references.
- Economic calendars.
- Research notes.
- Educational explanations.

Public research and private learning records
must have separate storage boundaries.

---

## 5. WEEKLY RESEARCH WORKFLOW

The principal research cycle is weekly.

Target preparation time:

Sunday, 6:00 PM West Africa Time.

Equivalent scheduling time:

17:00 UTC, subject to daylight-saving
and local-time verification.

The intended workflow:

STEP 1 — Review the completed week.

Collect relevant economic releases,
central-bank developments, bond movements,
commodity developments and geopolitical news.

STEP 2 — Verify the information.

Check the original sources, reporting periods,
publication dates and revisions.

STEP 3 — Interpret the completed week.

Explain the economic significance of the
developments and their transmission mechanisms.

STEP 4 — Prepare the coming week's calendar.

Identify scheduled releases, policy decisions,
speeches and important economic events.

STEP 5 — Examine expectations.

Record published consensus forecasts
only where a traceable source provides them.

STEP 6 — Prepare event analysis.

Explain previous results, available forecasts,
economic context and alternative possible outcomes.

STEP 7 — Integrate the curriculum.

Connect the weekly developments to the
learner's macroeconomic education.

STEP 8 — Publish and archive.

Preserve the completed report with its
research date, reporting period and sources.

The report is an information snapshot
prepared on Sunday.

It is not intended to refresh continuously
throughout the trading week.

---

## 6. AUTOMATION STRATEGY

The project should distinguish between
research automation and report publication.

### A. Scheduled workflow

GitHub Actions may be evaluated for
scheduled tasks.

Potential responsibilities:

- Run supported data-retrieval scripts.
- Validate available datasets.
- Generate report templates.
- Run calculations.
- Check links and data structures.
- Prepare archive files.
- Publish completed files.

A scheduled workflow does not automatically
guarantee comprehensive macroeconomic research.

### B. Research synthesis

The weekly report requires interpretation
of economic developments and news.

Where a suitable free and reliable automated
research source is unavailable, use a
documented research-assisted process.

Do not replace missing news research with
invented summaries.

### C. ChatGPT weekly research

The existing ChatGPT Sunday Macro Briefing
is a separate research workflow.

It may be used to prepare the weekly
intelligence report.

The ChatGPT scheduled briefing and the
GitHub application must not be described
as integrated unless an actual data-transfer
mechanism is implemented and tested.

### D. Scheduling limitations

GitHub Actions schedules may experience
delays and are not a guaranteed real-time
execution service.

Any scheduled process must have:

- Execution logs.
- Failure reporting.
- Duplicate-run protection.
- Data validation.
- A clear publication status.

If a scheduled process fails, the system
must not display an incomplete report
as successfully published.

---

## 7. DATA-SOURCE INTEGRATION

Prioritise free official economic sources.

Examples include:

### United States

- Federal Reserve.
- Bureau of Labor Statistics.
- Bureau of Economic Analysis.
- US Department of the Treasury.
- US Department of Labor.
- Federal Reserve Economic Data (FRED).
- Census Bureau.

### Eurozone

- European Central Bank.
- Eurostat.
- European Commission.

### United Kingdom

- Bank of England.
- Office for National Statistics.
- HM Treasury.

### Japan

- Bank of Japan.
- Statistics Bureau of Japan.
- Ministry of Finance.

### Canada

- Bank of Canada.
- Statistics Canada.

### Australia

- Reserve Bank of Australia.
- Australian Bureau of Statistics.

### New Zealand

- Reserve Bank of New Zealand.
- Stats NZ.

### Switzerland

- Swiss National Bank.
- Federal Statistical Office.

### China

- People's Bank of China.
- National Bureau of Statistics of China.
- State Administration of Foreign Exchange.

### Emerging markets

Include official sources for relevant economies,
including India, Brazil, Mexico, South Africa,
Nigeria, South Korea, Indonesia and Turkey.

### International institutions

- International Monetary Fund.
- World Bank.
- OECD.
- Bank for International Settlements.
- International Energy Agency.
- US Energy Information Administration.

These are proposed sources, not proof that
every dataset has an accessible free API.

For each dataset document:

- Source.
- Indicator.
- Series identifier.
- Access method.
- API availability.
- Historical coverage.
- Update frequency.
- Licensing or usage restrictions.
- Authentication requirements.
- Known limitations.

Do not assume every source offers
a downloadable API.

---

## 8. MARKET-DATA LIMITATIONS

Official economic statistics and financial
market prices are different categories of data.

The system must distinguish between them.

### Economic statistics

Use official government and institutional
sources wherever possible.

### Foreign exchange

Central-bank reference rates must not
be presented as live or executable FX prices.

A suitable source must be identified for
historical or reference FX observations.

### Bonds

Record the source, observation date,
maturity and yield convention.

### Gold and silver

Use a clearly identified market-data source.

Distinguish spot observations from futures
prices and other reference prices.

### Commodities

Identify the contract, exchange or reference
benchmark and measurement date.

Do not invent missing prices or imply
that delayed data are real-time.

If no reliable free source is available,
mark the relevant field unavailable.

---

## 9. ECONOMIC CALENDAR ARCHITECTURE

The calendar must support:

- Country.
- Date.
- Time in WAT.
- Indicator.
- Reporting period.
- Previous result.
- Revised previous result.
- Consensus forecast.
- Actual result when published.
- Official source.
- Event explanation.

Scheduled events must be stored separately
from published economic outcomes.

A forecast must never be represented
as an actual result.

If no verifiable consensus forecast exists,
display "Not available".

Time-zone conversion must account for
the relevant source's local time and
daylight-saving rules.

---

## 10. HISTORICAL DATA AND REPORT ARCHIVE

Recommended structure:

/
  index.html
  manifest.json
  service-worker.js

  assets/
    css/
    js/
    images/

  data/
    countries/
    indicators/
    calendar/
    market-data/

  reports/
    weekly/
      2026/
        YYYY-MM-DD/
          report.md
          calendar.json
          sources.json

  curriculum/
    lessons/
    assessments/
    explanations/

  Docs/
    PROJECT_BLUEPRINT.md
    DATA_SOURCE_REGISTER.md
    WEEKLY_INTELLIGENCE_FRAMEWORK.md
    CURRICULUM_AND_LEARNING_PATH.md
    TECHNICAL_ARCHITECTURE.md

The final directory structure may change
during implementation.

Never overwrite previous weekly reports.

Preserve publication dates and source records.

---

## 11. PROGRESSIVE WEB APPLICATION

The application should be designed as a
Progressive Web App where feasible.

Required components:

- Web application manifest.
- Appropriate application icons.
- HTTPS hosting.
- Service worker.
- Responsive layout.
- Installability support.
- Offline caching of selected content.

Offline functionality should include:

- Previously downloaded reports.
- Educational lessons.
- Saved public reference material.
- Cached application interface.

Live external information cannot be
retrieved without connectivity.

The application must communicate clearly
when information is cached or unavailable.

PWA installability must be tested on
supported Android browsers and devices.

---

## 12. RESPONSIVE DESIGN

The application must support Android
smartphones and tablets.

### Smartphone layout

- Single-column navigation.
- Compact dashboard.
- Expandable country profiles.
- Swipeable sections where appropriate.
- Readable charts.
- Touch-friendly controls.
- Collapsible research explanations.

### Tablet layout

- Expanded dashboard.
- Multi-column presentation.
- Side-by-side comparisons.
- Larger historical charts.
- Detailed data tables.
- Expanded research sections.

Support portrait and landscape orientation.

Do not simply shrink a desktop interface
to fit a smartphone screen.

---

## 13. PRIVACY AND SECURITY

The repository is public.

Therefore:

- Never commit passwords.
- Never commit API secrets.
- Never commit private access tokens.
- Never commit personal learning records.
- Never commit confidential research notes.

Use GitHub Actions secrets or an appropriate
secure secret-management mechanism for
server-side credentials.

Frontend JavaScript must not contain
private credentials.

Personal learning progress must remain
private and must not be exposed through
public report files.

The final cloud-sync implementation must
include appropriate authentication and
access controls.

---

## 14. COST AND SERVICE REQUIREMENTS

The initial target is zero recurring cost.

Evaluate services in this order:

1. Free official data sources.
2. Free open-source libraries.
3. GitHub public repository.
4. GitHub Pages.
5. Eligible free GitHub Actions usage.
6. Browser-based local storage.
7. Suitable free-tier cloud services.

Before adopting any service, verify:

- Current free-tier availability.
- Usage limits.
- Storage limits.
- Request limits.
- Authentication requirements.
- Commercial-use restrictions.
- Whether a payment method is required.

Do not make a paid service a mandatory
dependency without the owner's approval.

If a feature cannot be delivered reliably
within the free architecture, explain
the limitation and propose alternatives.

---

## 15. IMPLEMENTATION PHASES

### PHASE 1 — Foundation

- Review existing project documents.
- Confirm repository structure.
- Finalise application architecture.
- Confirm source-data access.
- Identify service limitations.
- Approve implementation plan.

### PHASE 2 — Application Foundation

- Create application entry point.
- Build responsive navigation.
- Establish design system.
- Create dashboard layout.
- Implement smartphone and tablet views.

### PHASE 3 — Research Modules

- Global macro dashboard.
- Country profiles.
- Central-bank intelligence.
- Economic calendar.
- Currency research.
- Bond market analysis.
- Gold and silver.
- Commodities.

### PHASE 4 — Data Integration

- Connect available official sources.
- Implement data validation.
- Create structured datasets.
- Add historical comparisons.
- Implement source traceability.

### PHASE 5 — Weekly Research and Archive

- Create Sunday report template.
- Build report generation workflow.
- Implement calendar preparation.
- Add source logs.
- Create historical report archive.

### PHASE 6 — Educational System

- Integrate curriculum.
- Build lesson pages.
- Add assessments.
- Add explanation desk.
- Implement learning progression.

### PHASE 7 — Personalisation and Synchronisation

- Evaluate private data storage.
- Implement authentication if selected.
- Add learning-record synchronisation.
- Test access controls.
- Keep personal records separate
  from the public repository.

### PHASE 8 — PWA and Testing

- Implement manifest.
- Implement service worker.
- Configure caching.
- Test installation.
- Test offline behaviour.
- Test Android phone and tablet layouts.
- Test data and report workflows.

### PHASE 9 — Deployment

- Configure GitHub Pages.
- Verify HTTPS.
- Publish application.
- Test public access.
- Document maintenance procedures.

---

## 16. ACCEPTANCE AND TESTING REQUIREMENTS

A feature must not be marked complete
until it has been implemented and tested.

Tests must cover:

- Smartphone usability.
- Tablet usability.
- Portrait orientation.
- Landscape orientation.
- Navigation.
- Historical report retrieval.
- Source-link functionality.
- Data validation.
- Missing-data handling.
- Calendar time conversion.
- PWA installation.
- Offline access.
- Private-data access controls.
- Scheduled workflow execution.
- Report archive preservation.

Record known limitations.

Do not claim successful cloud synchronisation
without testing an actual update across devices.

Do not claim scheduled report generation
without verifying a successful execution.

---

## 17. OWNER APPROVAL AND CHANGE CONTROL

This architecture is a proposed implementation
plan and is not evidence that the application
has already been built.

The owner must approve material changes
to:

- Technology choices.
- External services.
- Paid dependencies.
- Data providers.
- Privacy architecture.
- Application functionality.

Implementation should proceed in small,
testable stages.

Do not build all features simultaneously.

---

## 18. FINAL TECHNICAL PRINCIPLE

EFX_24™ Macro Intelligence must become
a practical, accessible and maintainable
global macroeconomic research workstation.

The initial system should prioritise
the essential weekly research workflow.

It should use free resources wherever
they can provide reliable results.

It must remain transparent about
technical limitations and data availability.

The objective is a dependable research
and educational platform, not an expensive
financial terminal.

No foreign-exchange signals.
No fabricated data.
No unnecessary subscriptions.
No untested functionality.
