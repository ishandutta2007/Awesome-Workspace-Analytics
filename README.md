# Awesome-Workspace-Analytics

# Top Workspace Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Productivity Intelligence, Workforce Behavior & Self-Hosted Analytics Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workspace Analytics**. These tools turn workplace activity—application usage, focus time, collaboration patterns, and occupancy data—into insights about how people actually work, so organizations can improve productivity, prevent burnout, and make evidence-based decisions about hybrid work and office space.

**Examples** include Microsoft Viva Insights, ActivTrak, Teramind, Hubstaff, Time Doctor, Pendo, Mixpanel, Tableau, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the activity-tracking and analytics layers**. **ActivityWatch** is the most mature privacy-first automatic time tracker—it logs active applications and window titles locally with extensible watchers, no cloud surveillance . **hiday** offers a transparent, self-hosted employee monitoring platform with a desktop agent for timer, idle detection, app and screenshot capture—built to be open with staff about what gets collected . **TraceCLI** is a privacy-first, AI-powered terminal activity tracker with productivity heatmaps, focus mode, and natural-language insights—all data stays on the machine . **Wakapi** provides open-source automated time tracking with customizable categories for individuals and teams . The gap versus SaaS is **cross-signal correlation and managed insights**—Viva Insights combines collaboration metadata with focus time and wellbeing signals, while open-source tools focus on activity capture and basic reporting.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Microsoft Viva Insights](https://www.microsoft.com/en-us/microsoft-viva/insights)**  
  **Workplace analytics within Microsoft Viva**—surfaces collaboration patterns, focus time, and wellbeing signals from Microsoft 365 metadata. **Best for**: Microsoft 365 organizations wanting productivity insights integrated with Teams and Outlook—accepting that insights are only as good as the underlying M365 usage.

- **[ActivTrak](https://www.activtrak.com/)**  
  **Employee monitoring and productivity analytics**—tracks application usage, website activity, and idle time; provides productivity trends and team comparisons. **Best for**: organizations wanting visibility into workforce activity—accepting that monitoring raises privacy and trust considerations.

- **[Teramind](https://www.teramind.co/)**  
  **Insider risk management and employee monitoring**—captures screens, keystrokes, and application usage with behavioral analytics and DLP. **Best for**: security-focused organizations needing monitoring with insider threat detection.

- **[Hubstaff](https://hubstaff.com/)**  
  **Time tracking with activity monitoring**—screenshots, app/URL tracking, and project budgets for remote teams. **Best for**: remote teams wanting productivity oversight with time tracking.

- **[Time Doctor](https://www.timedoctor.com/)**  
  **Time tracking and productivity monitoring**—screenshots, app/URL tracking, and payroll integrations. **Best for**: distributed teams needing detailed activity visibility.

- **[Pendo](https://www.pendo.io/)**  
  **Product analytics and in-app guidance**—tracks user behavior within applications to improve adoption and onboarding. **Best for**: product teams wanting behavioral analytics—not employee monitoring.

- **[Mixpanel](https://mixpanel.com/)**  
  **Product analytics**—event tracking, funnels, and retention analysis for digital products. **Best for**: product teams analyzing user behavior—not workplace monitoring.

- **[Tableau](https://www.tableau.com/)**  
  **Visual analytics platform**—can visualize workspace analytics data from warehouses. **Best for**: organizations wanting dashboards on top of collected workplace data.

## Open-Source GitHub Projects

- **[ActivityWatch](https://github.com/ActivityWatch/activitywatch)**  
  **Privacy-first, automatic open-source time tracker**—monitors app and window usage locally with extensible watchers; all data stays on your machine . **Best for**: individuals and teams wanting automatic activity capture without cloud surveillance—accepting that it is personal productivity tracking, not team analytics with centralized reporting.

- **[hiday](https://github.com/onja-org/hi-day)**  
  **Open-source time-tracking and productivity-monitoring app for distributed teams**—AGPL-3.0, self-hosted free for any team size . **Architecture**: pnpm monorepo with NestJS/PostgreSQL backend, Next.js frontend, and Electron desktop agent for timer, idle detection, app and screenshot capture . **Transparency-first**: admins choose what gets collected, people are told about it, and nothing is tracked in secret . **Best for**: teams wanting transparent, self-hosted monitoring with timesheets and reports—accepting that payroll and client invoicing are still planned.

- **[TraceCLI](https://pypi.org/project/tracecli/)**  
  **Privacy-first, AI-powered activity tracker and productivity coach**—lives in your terminal; all data stored locally in `~/.tracecli/trace.db` . **Features**: GitHub-style productivity heatmap, focus mode with distraction detection, AI insights and natural-language queries ("What was my most used app on Monday?"), configurable productive/distraction rules . **Best for**: developers and CLI users wanting personal productivity analytics—accepting that it is a personal tool, not team analytics.

- **[Wakapi](https://github.com/muety/wakapi)**  
  **Open-source automated time tracking**—tracks time spent on tasks and projects with customizable categories; suitable for individuals and teams . **Best for**: developers wanting automatic coding-time tracking—accepting that it is focused on coding activity, not general workspace analytics.

### Additional Strong Open-Source Options

- **Tockler** — Open-source automatic desktop time tracker—monitors active window title and idle time across Mac, Linux, and Windows . **Best for**: individuals wanting automatic desktop activity tracking with privacy.
- **arbtt** — Automatic, rule-based time tracker daemon—records window titles and active applications every minute, then categorizes with customizable rules . **Best for**: users wanting rule-based categorization of computer usage—accepting that it is a personal analytics tool, not a team platform.
- **screen-time-tracker** — Minimalist Python tracker—records application usage time and provides insights into computer usage habits . **Best for**: simple personal usage tracking.
- **WorkClock** — Smart attendance management system based on Flask—automated clock-in/out and attendance record management . **Best for**: teams wanting basic attendance tracking—not full workspace analytics.

**Frameworks for building custom systems**: For **privacy-first personal activity tracking**, **ActivityWatch** provides automatic app/window capture with local storage—no cloud dependency . For **transparent, self-hosted team monitoring with timesheets**, **hiday** provides a NestJS/Next.js/Electron stack with idle detection and screenshot capture—built to be open with staff about what is collected . For **terminal-based personal productivity analytics**, **TraceCLI** provides heatmaps, focus mode, and AI insights—all local . For **automatic coding-time tracking**, **Wakapi** provides customizable categories for individuals and teams . **No open-source project matches Viva Insights' cross-signal correlation** of collaboration metadata, focus time, and wellbeing—that is a commercial platform capability .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Workspace analytics vs. product analytics are distinct**: **ActivTrak**, **Teramind**, **Hubstaff**, and **Time Doctor** are **employee monitoring/productivity platforms**—they track how people work. **Pendo** and **Mixpanel** are **product analytics platforms**—they track how users interact with applications. **Viva Insights** is **workplace collaboration analytics**—it surfaces patterns from M365 metadata. These solve different problems and are not interchangeable.
- **Monitoring raises privacy and trust considerations**: **hiday** is explicitly designed to be transparent—admins choose what gets collected, people are told about it, and nothing is tracked in secret . **ActivityWatch** and **TraceCLI** keep all data local—no cloud surveillance . **ActivTrak** and **Teramind** capture screenshots and keystrokes—evaluate against your privacy policies and local regulations.
- **Open-source workspace analytics is personal-first**: ActivityWatch, TraceCLI, and arbtt are designed for **individual productivity tracking**—they do not provide centralized team dashboards or cross-user comparisons. **hiday** is the exception—it provides team timesheets and reports for self-hosted deployments .
- **hiday is AGPL-3.0**: If you run a modified version for other people—including over a network—you must make your source available to them under the same license .

---

**Made for HR leaders, people-ops teams, and IT administrators evaluating workspace analytics and employee productivity infrastructure.**  
Let's make workspace analytics choices more open, privacy-aware, and honestly scoped.
