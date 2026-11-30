# Shared brief for research subagents

Read /home/user/Claude-/RULES.md first and obey it strictly (read-only web research; no logins; tiered sources; every number needs URL + page date; UNVERIFIED if no Tier 1/2; today is 2026-11-30; ignore advice older than 2026-05-30 unless a Tier 1 page confirms it still applies).

CONTEXT: Fictional adult AI personas (women), disclosed as AI (Instagram "AI-generated"/AI info label on, "IA" in bio). Brazilian audience, mainly men 25-55. SFW lifestyle, fitness, fashion, football (Flamengo). Instagram main platform. 2 profiles now, scaling to 10-20 with hired staff. Current routine/profile: 4 photos + 1 video per day; videos copy the FORMAT (not footage) of viral videos from competing AI-influencer profiles. Manual engagement: following followers of competitor profiles + commenting on competitors' posts. Possible paid budget R$100-500/profile/month.

TOOLS: Use WebSearch (load it via ToolSearch "select:WebSearch" if needed) and WebFetch (or the web-fetch agent if WebFetch is not available to you) to read pages. Prefer Tier 1 pages (help.instagram.com, about.instagram.com, creators.instagram.com, transparency.meta.com, facebook.com/business/help, tiktok.com/community-guidelines, support.tiktok.com, newsroom.tiktok.com, ads.tiktok.com/help, support.google.com/youtube, blog.youtube, help.snapchat.com, etc.) and Adam Mosseri's own posts. Use Tier 2 (Later, Hootsuite, Sprout, Buffer, Social Media Today, TechCrunch, The Verge) for dates/data. Tier 3 only as leads.

OUTPUT (write files; create them early and append as you go so nothing is lost):
1. research/<GROUP>-notes.md — one line per finding: `claim | source URL | page date (or "undated, fetched 2026-11-30") | tier | confidence (H/M/L)`. Group by sub-question. Record explicitly when something could NOT be verified.
2. research/<GROUP>-tactics.csv — header: `tactic,platform,speed,ban_risk,evidence,cost_brl_month,effort_h_day,scalable_20,source_urls` (speed 1-5 = how fast it adds followers/reach; ban_risk 1-5 where 5=high; evidence 1-5 where 5 = Tier 1 confirmed, 3 = Tier 2 confirmed, ≤2 = Tier 3/unverified; cost numeric R$ or 0; effort numeric hours/day; scalable Y/N; source_urls separated by " ; "). Quote fields containing commas.
3. Final reply to me (≤700 words): the most decision-relevant findings with URLs and dates, plus a list of what stayed UNVERIFIED. Do not pad.

Be honest: if official sources don't give a number (e.g. follow limits), say so; do not quote guru numbers as fact. Budget your effort: ~25-40 page fetches max.
