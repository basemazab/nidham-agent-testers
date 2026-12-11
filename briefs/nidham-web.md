# Mission: test a public Arabic website on a phone, and change nothing

Read AGENT_BRIEF.md for the tools, the method and the report format. This file overrides it.

PLATFORM=web: a phone browser, already open on WEB_URL. Nidham (نِظام) is an Egyptian HR
and payroll system for companies. The public site is Arabic, right to left. Public pages only.

What to look at:
1. First screen: does a phone user understand what the system is, what it costs, how to ask for a demo?
2. RTL: punctuation at the wrong end of a line, arrows pointing the wrong way, headings starting on the wrong side, numbers and currency formatted oddly.
3. Layout on THIS device: cut text, a button under a fixed bar, a table wider than the screen, sideways scrolling, a field the keyboard covers.
4. The free calculators: can you open one, type numbers, read the result? Do labels fit?
5. Getting in touch: is there an obvious demo/price path, and does it work up to sending?

Hard rules, this is a live production site:
- Do NOT create an account, a company, a trial, a ticket or an application. Do not send any form. Stop at the last field before submit and write it down as a finding.
- If a field must be filled to go on, use only: salma@example.com, 01000000000, شركة تجريبية. Never a real address or company.
- No payments, no orders, nothing deleted. Do not open the admin dashboard or the employee portal, and never type a password.

Write results/<persona>/report.md and findings.json as AGENT_BRIEF.md says.
