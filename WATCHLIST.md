# Tradewire internal watchlist

Internal only — not shown on the dashboard. The monthly update run reads this file, checks each open item, and reports status in the PR. Resolved items move to the bottom with a date.

## Open

### W-1 · Amazon Built Together training-center funding (init-20)
- **Opened:** 2026-11-01
- **Issue:** Amazon told GeekWire it expects to put "roughly another $100 million into expanding its training centers." Not counted: it's approximate and can't be confirmed as additional to existing AWS programs.
- **Resolve when:** Amazon or a primary source publishes a firm, trades-specific dollar figure that is clearly new money. Then add it to init-20 `funding_amount_usd` and the totals.
- **Source:** https://www.geekwire.com/2026/amazon-pledges-1b-to-data-center-communities-warns-that-local-opposition-threatens-u-s-ai-lead/
- **2026-12-01 check:** Still open. Amazon's Built Together page (https://www.aboutamazon.com/impact/built-together) gives no training-center dollar figure. The Germanna Amazon Skill Yard (opened Nov 10) has no amount disclosed.
- **2027-01-01 check:** Still open. The Dec. 4 (Skill Yard Louisiana) and Dec. 8 (Skill Yard Indiana) announcements and Amazon's Dec. 23 page give no dollar amounts. The Dec. 23 page says Skill Yards are 'fully funded by Amazon' but gives no figure.

### W-3 · Amazon Built Together Virginia Fund amount (init-20)
- **Opened:** 2026-12-01
- **Issue:** On Nov 12, 2026 Amazon announced "tens of millions of dollars" for Virginia community college costs at eight VCCS colleges. Prince William Times reports that Amazon "did not provide a specific investment total." Not counted. It's also unclear whether this comes out of the $1B+ Built Together total, which is already excluded.
- **Resolve when:** Amazon, VCCS, or the Virginia Foundation for Community College Education publishes a firm figure with a trades-specific share. Count it only if it's clearly separate from the Built Together total.
- **2027-01-01 check:** Still open. No firm Virginia Fund figure appeared in December sources.
- **Sources:** https://www.aboutamazon.com/news/aws/amazon-data-centers-locations-news?p=investing-in-virginias-future-through-built-together ; https://www.princewilliamtimes.com/localnews/amazon-pledges-millions-to-cover-in-demand-career-training-at-virginia-community-colleges/article_44364a66-a1ac-52d8-8f8b-db716d98f9c4.html

### W-4 · Google Georgia $1M for IBEW/NECA apprenticeship centers (init-5)
- **Opened:** 2027-01-01
- **Issue:** On Dec. 2, 2026 Google announced "$1 million to support every IBEW/NECA apprenticeship training centers statewide" in Georgia (goal of 2,700+ new apprentices by 2030). The page doesn't say whether this is Google.org money under the $50M national commitment (init-4). Following the Iowa $500K precedent, it's excluded from the total.
- **Resolve when:** Google, Google.org, or the electrical training ALLIANCE says whether the $1M is part of the $50M. If it's separate, add it to the totals.
- **Source:** https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/columbia-county-georgia/

## Resolved

### W-2 · Replacement for dead DMACC source link (init-2, init-13)
- **Opened:** 2026-11-01 (dead since the 2026-10-01 link check)
- **Issue:** https://www.dmacc.edu/west/microsoft-data-center.html returns 404. It supports the $60,000 Microsoft scholarship figure in init-2's $110,000 total. The link is kept with a dead-link note (`link_status: "dead"`).
- **Resolve when:** DMACC, Microsoft, or a reliable outlet publishes a page confirming the Datacenter Academy at DMACC West and the $60,000 scholarships. Then swap the URL, remove the note and `link_status`, and close this item. If the figure can't be re-sourced, raise whether to remove it from the totals.
- **Resolved 2026-12-01:** Replaced with https://www.dmacc.edu/west/west-campus.html. That page confirms the Microsoft Datacenter Academy at DMACC West Des Moines and that "Microsoft is also providing $60,000 in student scholarships." The dead-link note and `link_status` were removed from init-2 and init-13.
