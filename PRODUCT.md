# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML5, CSS and vanilla JavaScript in one page; no build step or framework (inferred from "simple HTML5 page").

## Users

Developers and API users who want to schedule DeepSeek API work in cheaper off-peak periods, including people outside China who need the Beijing-time windows stated plainly.

## Product Purpose

Show the 2027 DeepSeek off-peak windows at a glance: ordinary weekdays have two peak bands and three off-peak windows, while weekends and Chinese public holidays are off-peak all day. Success means a visitor can tell within seconds whether a given day or hour is off-peak and when the next all-day break arrives.

## Positioning

A visual 2027 time-almanac tied to the official State Council holiday schedule, not a generic weekday/weekend calculator. It makes the holiday effect and the weekend make-up-workday edge case explicit.

## Operating Context

Used while planning batch jobs, evaluations or API spend. The authoritative rule is DeepSeek's Models & Pricing page; the holiday dates come from the State Council General Office notice for 2027.

## Capabilities and Constraints

- Off-peak rule: Beijing time (UTC+8), Monday–Friday excluding Chinese public holidays, peak is 09:00–12:00 and 14:00–18:00; all other hours are off-peak. Weekends and public holidays are off-peak all day. Off-peak rates are half of peak rates.
- Data covers calendar year 2027 and uses Beijing calendar dates for holiday classification.
- The `Check a date` selection persists across reloads in `localStorage`; invalid or unavailable stored values fall back to 2027-01-01.
- 24-hour visual day bars, a 12-month colour-coded calendar, a holiday table, a make-up workday note, and a 班 badge legend.
- A time zone selector converts daily belts, per-date windows, date results and cell descriptions to any IANA time zone (with a detected local-device option), while calendar dates and day types stay on the Beijing calendar. Default display zone is Beijing (UTC+08:00); the selected zone persists across reloads in `localStorage` and falls back to Beijing when unavailable or invalid.
- Weekend make-up workdays remain off-peak because the rule is framed by Monday–Friday and weekends, not by statutory working days.
- All windows and date classifications are defined in Beijing time (UTC+8); converted clock times handle daylight saving per selected date and show day-offset markers relative to the Beijing date.
- No live pricing figures beyond the published 50% off-peak discount; no claims about future schedule changes.

## Evidence on Hand

- DeepSeek Models & Pricing: https://api-docs.deepseek.com/quick_start/pricing/
- State Council 2027 holiday notice (国办发明电〔2026〕10号): https://www.gov.cn/zhengce/zhengceku/202611/content_7085102.htm

## Product Principles

- The schedule is the interface; decoration stays out of the way of reading dates and windows.
- Show the real hours, not just badges or adjectives.
- Keep Beijing dates and converted clock times clearly distinguished.
- State edge cases plainly: weekend make-up workdays, holiday boundaries, timezone.

## Accessibility & Inclusion

Readable contrast, semantic headings and month tables, skip link, native title tooltips for individual dates, no meaning carried by colour alone, responsive down to mobile widths. (Inferred; no specific standard was requested.)
