# Salary Calculator Nigeria

Gross-to-net take-home pay calculator for Nigeria. Single-file static site (`index.html`, inline CSS/JS), built 2026-12-30 to Zain's website method and the engineering rules bundle in `../../RULES.md`. Scope is deliberately distinct from the PAYE site (decision P1): this site is the full payslip; the PAYE site is tax-only with band detail. The two cross-link and share the same tested 2026 tax engine.

Placeholder live URL: https://salary-calculator-nigeria.pages.dev/ — replace canonical/OG/Twitter/JSON-LD/sitemap/robots URLs if Cloudflare assigns a suffixed subdomain.

## Inputs
- Pay period for pay amounts: monthly or annual (annual values are divided by 12 internally).
- Basic salary, housing allowance, transport allowance, other allowances (₦).
- Pension: on/off (default on), optional pensionable-pay override (default basic + housing + transport).
- NHF: on/off (default **off**, decision P2), base selector basic (default) / monthly income, optional actual monthly amount override.
- Health: on/off (default **off**), actual monthly amount, "Use 5% of basic salary" helper.
- Annual rent actually paid (for rent relief), other eligible annual reliefs, other payslip deductions.

## Formula
- Gross (monthly) = basic + housing + transport + other allowances.
- Employee pension = 8% × pensionable pay. Employer pension = 10% × pensionable pay, shown separately, never deducted.
- NHF = 2.5% × selected base, or the actual amount entered.
- Health = amount entered. Employer health guide = 10% × basic, shown separately when health is on.
- Rent relief = min(20% × annual rent paid, ₦500,000).
- Annual chargeable income = max(0, annual gross − 12 × (pension + NHF + health) − rent relief − other reliefs).
- PAYE: Nigeria Tax Act 2025 bands on annual chargeable income — first ₦800,000 at 0%, next ₦2,200,000 at 15%, next ₦9,000,000 at 18%, next ₦13,000,000 at 21%, next ₦25,000,000 at 23%, above ₦50,000,000 at 25%. Monthly PAYE = annual ÷ 12 (even-month estimate). Gross at or below ₦70,000/month ⇒ PAYE ₦0 (minimum-wage exemption).
- Net = gross − employee pension − NHF − health − PAYE − other deductions. Monthly and annual net shown itemised.

## Sources (checked 30 Dec 2026, see ../../research.md)
- Nigeria Tax Act 2025 gazette: https://lirs.gov.ng/assets/docs/Gazette%20-%20NIGERIA%20TAX%20ACT,%202025.pdf
- Nigeria Revenue Service: https://www.nrs.gov.ng/page/nigeria-tax-reform-bill
- PenCom FAQ 2023: https://www.pencom.gov.ng/wp-content/uploads/2023/09/FREQUENTLY-ASKED-QUESTIONS-2023.pdf
- NHIA FAQ: https://www.nhia.gov.ng/faq/
- FMBN NHF Act copy: https://fmbn.gov.ng/backend/storage/uploads/37UNgpzsyASabzhQCnHuyzFtIpnsfmW2ODvAmQSG.pdf

Known conflicts handled on-page: NHF base/compulsion (I3), pension base ≠ gross (I4), NHIA split mismatch (I5), old PITA/CRA content obsolete (I2), monthly annualisation estimate (I16).

## Verification (scripted, 2026-12-30)
JS extracted and run under Node with a DOM stub; HTML tag balance, duplicate IDs, JSON-LD validity, ad-slot count and cross-links checked by script. All passed:
- Salary T1: pension ₦21,600, NHF ₦3,750, health ₦7,500, PAYE ₦27,072.50/mo, **net ₦240,077.50/mo**; employer pension ₦27,000, employer health ₦15,000.
- Salary T2: gross ₦70,000 ⇒ PAYE ₦0; pension ₦5,600, NHF ₦875, health ₦1,750 ⇒ **net ₦61,775**; pension-only **net ₦64,400**.
- PAYE high-earner test: chargeable ₦55,660,000 ⇒ annual PAYE ₦11,845,000 (₦987,083.33/mo).
- Band boundaries: ₦800,000 ⇒ ₦0; ₦3,000,000 ⇒ ₦330,000; ₦50,000,000 ⇒ ₦10,430,000.
- Annual-period entry reproduces T1 net exactly; default page state (NHF/health off) net ₦249,388, PAYE ₦29,012.
- NHF monthly-income base, pensionable override, comma parsing, blank/negative/non-numeric inputs (clamped, no NaN) all pass.
- Ad placeholder slots: exactly 13 (728×90 ×4 with 320×50 mobile fallback noted, 300×250 ×5, 320×50 ×2 incl. sticky with close button, 160×600 side rails ×2 desktop-only). No ad scripts or keys.
- Privacy: localStorage used only for theme; financial inputs never stored or sent.

Enemy-eye flaws found and fixed during build: employer contributions must not reduce net (separate note, tested); NHF/health must not auto-deduct (default off); pension on gross would overstate (split inputs + override); minimum-wage PAYE exemption must not zero pension; negative/blank inputs clamped; pensionable > gross and deductions > gross produce visible warnings; side rails hidden below 1440px and sticky ad closable so 390px layout cannot overflow.

## TODOs before launch
- [ ] Replace placeholder URL everywhere if Cloudflare assigns a different subdomain.
- [ ] Insert the real Google Search Console verification meta tag (HTML comment marks the spot; exactly one tag).
- [ ] Re-verify ₦70,000 minimum wage and 2026 PAYE bands against official sources at launch; update "checked" date.
- [ ] Live mobile check at 390px after deploy (theme toggle, calculator, sticky ad close, no overflow) before calling it done.
- [ ] Confirm the other six cross-linked sites are live at their placeholder slugs, or update links.

- Ads implemented locally 2026-12-30: real Adsterra clean banner units (728x90/300x250/320x50/160x600) in all 13 slots via same-origin `ad-frame.html` (key/size whitelist validation). Pending: push, deploy, live verification. Note: Adsterra has no finance category (Other used) and no gambling blocklist control was found; adult ads OFF. Gambling is not claimed blocked.

- Mobile ad-placement polish 2026-12-30: result amounts nowrap (no mid-number splits), tables fit 390px, sticky-ad footer padding + safe-area, exact-size centred ad slots, 44px tap targets. Pending: push, deploy, live mobile check.
