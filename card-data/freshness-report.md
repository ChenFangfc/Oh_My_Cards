# Card data freshness report

Generated 2026-12-07T20:25:06.330Z · ruleset `2026.11.01.13`

| Metric | Value |
| --- | --- |
| Cards in catalog | 189 |
| Source pages crawled | 189 |
| Pages reachable (HTTP 200) | 181 |
| Findings | 111 (9 high / 91 medium / 11 low) |
| Median review age | 37 days |
| Oldest review date | 2026-05-17 |

> **9 high-severity findings need a human decision before the next release.**

Extracted values are *signals, not truth*. Issuer pages list other cards'
fees in comparison tables and vary offers by region, so every proposed
change must be confirmed against the issuer page before editing `catalog.ts`.

### Product may be discontinued (2)

- **#7 Citi Custom Cash** (Citi) — 🔴 High
  - Page contains "no longer accepting applications" style language. Confirm and mark the card closed.
  - https://www.citi.com/credit-cards/citi-custom-cash-credit-card
- **#122 Hawaiian Airlines Business Mastercard** (Barclays / Hawaiian Airlines) — 🔴 High
  - Page contains "no longer accepting applications" style language. Confirm and mark the card closed.
  - https://frequentmiler.com/hawaiian-airlines-cards-issued-by-barclays-still-available-for-now/

### Annual fee disagrees with issuer page (10)

- **#8 American Express Gold Card** (American Express) — 🔴 High
  - The page states a single annual fee and it does not match the catalog.
  - catalog: `325` · page: `0`
  - https://www.americanexpress.com/us/credit-cards/card/gold-card/
- **#112 U.S. Bank Shopper Cash Rewards Visa Signature** (U.S. Bank) — 🔴 High
  - The page states a single annual fee and it does not match the catalog.
  - catalog: `95` · page: `0`
  - https://www.usbank.com/credit-cards.html
- **#118 Navy Federal Visa Signature Flagship Rewards** (Navy Federal Credit Union) — 🔴 High
  - The page states a single annual fee and it does not match the catalog.
  - catalog: `49` · page: `95`
  - https://www.navyfederal.org/about/press-releases/2026-press-releases/Flagship-Premier-Launch.html
- **#145 TD Clear Visa Platinum** (TD Bank) — 🔴 High
  - The page states a single annual fee and it does not match the catalog.
  - catalog: `120` · page: `0`
  - https://www.td.com/us/en/personal-banking/credit-cards/prequal-option-1/clear
- **#151 American Express Business Green Rewards** (American Express) — 🔴 High
  - The page states a single annual fee and it does not match the catalog.
  - catalog: `95` · page: `0`
  - https://www.americanexpress.com/us/credit-cards/business/business-credit-cards/american-express-business-green-card-amex/
- **#180 HSBC Revolution Credit Card** (HSBC Singapore) — 🔴 High
  - The page states a single annual fee and it does not match the catalog.
  - catalog: `0` · page: `2.5`
  - https://www.hsbc.com.sg/credit-cards/products/revolution/
- **#182 Standard Chartered Smart Credit Card** (Standard Chartered Singapore) — 🔴 High
  - The page states a single annual fee and it does not match the catalog.
  - catalog: `99.19` · page: `91`
  - https://www.sc.com/sg/credit-cards/smart-credit-card/
- **#62 Citi / AAdvantage Executive World Legend Mastercard** (Citi / American Airlines) — 🟡 Medium
  - Several fee figures on the page, none matching the catalog. Likely a comparison rail — confirm manually.
  - catalog: `695` · page: `0, 175`
  - https://www.citi.com/credit-cards/citi-aadvantage-executive-credit-card
- **#115 U.S. Bank Business Leverage Visa Signature** (U.S. Bank) — 🟡 Medium
  - Several fee figures on the page, none matching the catalog. Likely a comparison rail — confirm manually.
  - catalog: `95` · page: `0, 295`
  - https://www.usbank.com/business-banking/business-credit-cards/business-leverage-rewards-credit-card.html
- **#133 Wells Fargo One Key+ Card** (Wells Fargo) — 🟡 Medium
  - Several fee figures on the page, none matching the catalog. Likely a comparison rail — confirm manually.
  - catalog: `99` · page: `0, 95`
  - https://creditcards.wellsfargo.com/

### Source page unreachable (5)

- **#26 PNC Cash Unlimited** (PNC Bank) — 🟡 Medium
  - Request failed after retries: AbortError: This operation was aborted
  - https://www.pnc.com/en/personal-banking/banking/credit-cards/pnc-cash-unlimited-visa-credit-card.html
- **#74 PNC Cash Rewards Visa** (PNC Bank) — 🟡 Medium
  - Request failed after retries: AbortError: This operation was aborted
  - https://www.pnc.com/en/personal-banking/banking/credit-cards/pnc-cash-rewards-visa-credit-card.html
- **#82 BMO eclipse Visa Infinite** (BMO) — 🟡 Medium
  - Request failed after retries: AbortError: This operation was aborted
  - https://www.bmo.com/main/personal/credit-cards/bmo-eclipse-visa-infinite/
- **#88 American Express Classic Green Card** (American Express) — 🟡 Medium
  - Request failed after retries: TypeError: fetch failed
  - https://www.americanexpress.com/en-us/company/legal/cardmember-agreements/
- **#149 Bread Cashback American Express** (Bread Financial / Comenity Capital Bank) — 🟡 Medium
  - Request failed after retries: TypeError: fetch failed
  - https://www.americanexpress.com/en-us/network/breadfinancial/credit-cards/bread-cashback-card.html

### Source page moved (6)

- **#62 Citi / AAdvantage Executive World Legend Mastercard** (Citi / American Airlines) — 🟡 Medium
  - sourceUrl redirects to https://www.citi.com/credit-cards/citi-aadvantage-executive-world-legend-mastercard. Update sourceUrl, and check whether the product changed.
  - https://www.citi.com/credit-cards/citi-aadvantage-executive-credit-card
- **#71 Discover it Secured Cash Back** (Capital One / Discover) — 🟡 Medium
  - sourceUrl redirects to https://www.discover.com/credit-cards/secured-credit-card/. Update sourceUrl, and check whether the product changed.
  - https://www.discover.com/credit-cards/secured/
- **#92 Chase Slate Credit Card** (Chase) — 🟡 Medium
  - sourceUrl redirects to https://creditcards.chase.com/balance-transfer-credit-cards/slate. Update sourceUrl, and check whether the product changed.
  - https://creditcards.chase.com/no-annual-fee-credit-cards/slate-credit-cards
- **#115 U.S. Bank Business Leverage Visa Signature** (U.S. Bank) — 🟡 Medium
  - sourceUrl redirects to https://www.usbank.com/business-banking/business-credit-cards.html?ecid=PS_570152&ds_e=MICROSOFT&ds_c=SB+Business+Essentials_Rewards_Nonbrand_Prospect_All_All_NAT+25549&ds_a=SB_Triple+Cash_Rewards_Nonbrand_Prospect_All_All_NAT&ds_k=business+rewards+card&ds_kids=379306706&i=1&gclid=66f9dea749d6146dd2f8b5b2bba68ad4&gclsrc=3p.ds&&msclkid=66f9dea749d6146dd2f8b5b2bba68ad4&gclid=66f9dea749d6146dd2f8b5b2bba68ad4&gclsrc=3p.ds. Update sourceUrl, and check whether the product changed.
  - https://www.usbank.com/business-banking/business-credit-cards/business-leverage-rewards-credit-card.html
- **#169 BECU Cash Back Visa** (BECU) — 🟡 Medium
  - sourceUrl redirects to https://www.becu.org/everyday-banking/credit-card/cash-back-credit-card. Update sourceUrl, and check whether the product changed.
  - https://www.becu.org/everyday-banking/credit-card/cash-back-visa
- **#176 Citi Cash Back Card (Hong Kong)** (Citi Hong Kong) — 🟡 Medium
  - sourceUrl redirects to https://www.citibank.com.hk/en/credit-cards/cashback-card/index.html. Update sourceUrl, and check whether the product changed.
  - https://www1.citibank.com.hk/english/credit-cards/cash-back-card

### Issuer page changed since last crawl (27)

- **#3 Chase Freedom Unlimited** (Chase) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (10 -> 12), statement credit (0 -> 2), points (16 -> 18), cash back (33 -> 43), foreign transaction (3 -> 5)
  - https://creditcards.chase.com/cash-back-credit-cards/freedom/unlimited
- **#4 Chase Freedom Flex** (Chase) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (12 -> 10), statement credit (2 -> 0), points (18 -> 16), cash back (60 -> 47), bonus (23 -> 20), foreign transaction (9 -> 7)
  - https://creditcards.chase.com/cash-back-credit-cards/freedom/flex
- **#28 United Quest Card** (Chase / United Airlines) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (12 -> 10), statement credit (40 -> 29), points (11 -> 8), miles (96 -> 77), cash back (5 -> 3), bonus (33 -> 30), global entry (6 -> 4), tsa precheck (7 -> 5), foreign transaction (8 -> 3)
  - https://creditcards.chase.com/travel-credit-cards/united/united-quest
- **#36 Marriott Bonvoy Boundless** (Chase / Marriott Bonvoy) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (13 -> 11), cash back (5 -> 3), foreign transaction (8 -> 4)
  - https://creditcards.chase.com/travel-credit-cards/marriott-bonvoy/boundless
- **#37 World of Hyatt Credit Card** (Chase / Hyatt) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (8 -> 10), cash back (3 -> 5), foreign transaction (4 -> 8)
  - https://creditcards.chase.com/travel-credit-cards/world-of-hyatt-credit-card
- **#47 Chase Ink Business Preferred** (Chase) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (6 -> 8), statement credit (0 -> 1), points (31 -> 43), cash back (3 -> 8), foreign transaction (4 -> 9)
  - https://creditcards.chase.com/business-credit-cards/ink/business-preferred
- **#49 Chase Ink Business Unlimited** (Chase) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (8 -> 10), statement credit (0 -> 1), points (14 -> 16), cash back (26 -> 31), foreign transaction (3 -> 5)
  - https://creditcards.chase.com/business-credit-cards/ink/unlimited
- **#50 Prime Visa** (Chase / Amazon) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (6 -> 8), points (19 -> 20), cash back (3 -> 6), foreign transaction (4 -> 7)
  - https://creditcards.chase.com/cash-back-credit-cards/amazon-prime-rewards
- **#53 Southwest Rapid Rewards Premier** (Chase / Southwest Airlines) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (8 -> 6), points (64 -> 62), cash back (5 -> 3), foreign transaction (9 -> 5)
  - https://creditcards.chase.com/travel-credit-cards/southwest/premier
- **#54 Marriott Bonvoy Bold** (Chase / Marriott) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (8 -> 6), cash back (5 -> 3), foreign transaction (8 -> 4)
  - https://creditcards.chase.com/travel-credit-cards/marriott-bonvoy/bold
- **#55 IHG One Rewards Credit Card** (Chase / IHG) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (10 -> 8), points (74 -> 72), cash back (5 -> 3), foreign transaction (8 -> 4)
  - https://creditcards.chase.com/travel-credit-cards/ihg-rewards-club/one-rewards
- **#64 Hawaiian Airlines World Elite Mastercard** (Barclays / Hawaiian Airlines) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: lounge (2 -> 3), global entry (1 -> 0), priority pass (0 -> 1)
  - https://yourmileagemayvary.com/2026/10/01/hawaiian-airlines-card-atmos-rewards/
- **#70 Discover it Student Cash Back** (Capital One / Discover) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (5 -> 6), cash back (25 -> 29), bonus (0 -> 1)
  - https://www.discover.com/credit-cards/student-credit-card/it-card/
- **#81 Scotiabank Passport Visa Infinite +** (Scotiabank) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: points (101 -> 103), miles (9 -> 7), bonus (48 -> 62), foreign transaction (28 -> 30)
  - https://www.scotiabank.com/ca/en/personal/credit-cards/visa/passport-infinite-card.html
- **#93 Chase Ink Business Premier** (Chase) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (9 -> 7), statement credit (1 -> 0), points (16 -> 14), cash back (44 -> 39), foreign transaction (5 -> 3)
  - https://creditcards.chase.com/business-credit-cards/ink/premier
- **#96 Southwest Rapid Rewards Performance Business** (Chase / Southwest Airlines) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (7 -> 9), points (35 -> 37), cash back (3 -> 5), foreign transaction (4 -> 9)
  - https://creditcards.chase.com/business-credit-cards/southwest/performance-business
- **#97 Southwest Rapid Rewards Premier Business** (Chase / Southwest Airlines) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (9 -> 7), points (33 -> 31), cash back (5 -> 3), foreign transaction (9 -> 4)
  - https://creditcards.chase.com/business-credit-cards/southwest/premier-business
- **#108 Wells Fargo Autograph Journey** (Wells Fargo) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (10 -> 6), points (49 -> 51), cash back (3 -> 4), bonus (18 -> 11), foreign transaction (1 -> 6)
  - https://creditcards.wellsfargo.com/autograph-journey-visa-credit-card/
- **#109 Wells Fargo Attune** (Wells Fargo) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (21 -> 41), statement credit (2 -> 4), points (68 -> 79), cash back (2 -> 1), bonus (44 -> 36)
  - https://creditcards.wellsfargo.com/
- **#131 Wells Fargo Signify Business Cash** (Wells Fargo) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (15 -> 11), bonus (6 -> 4)
  - https://creditcards.wellsfargo.com/business-credit-cards/signify-business-cash-credit-card/
- **#137 AAA Daily Advantage Visa Signature** (AAA / Comenity Capital Bank) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: statement credit (8 -> 7), cash back (31 -> 29)
  - https://mwg.aaa.com/credit-card
- **#138 AAA Travel Advantage Visa Signature** (AAA / Comenity Capital Bank) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: statement credit (8 -> 7), cash back (31 -> 29)
  - https://mwg.aaa.com/credit-card
- **#159 United Club Business Card** (Chase / United) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (13 -> 11), statement credit (42 -> 30), points (7 -> 6), miles (88 -> 69), cash back (5 -> 3), lounge (6 -> 5), foreign transaction (8 -> 3), authorized user (22 -> 21)
  - https://creditcards.chase.com/business-credit-cards/united/united-club-business
- **#171 HSBC Red Credit Card** (HSBC Hong Kong) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: welcome offer (3 -> 1)
  - https://www.hsbc.com.hk/credit-cards/products/red/
- **#173 Standard Chartered Cathay Mastercard** (Standard Chartered Hong Kong / Cathay) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: miles (161 -> 177), welcome offer (23 -> 13)
  - https://www.sc.com/hk/credit-cards/cathay/
- **#178 UOB One Card** (UOB Singapore) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: bonus (15 -> 12)
  - https://www.uob.com.sg/personal/cards/cashback/one-card.page
- **#183 IHG One Rewards Premier Select Credit Card** (Chase / IHG) — 🟡 Medium
  - Page text changed since 2026-11-30 in terms that affect card rules.
  - changed terms: annual fee (10 -> 12), statement credit (14 -> 22), points (76 -> 81), cash back (3 -> 5), bonus (23 -> 25), global entry (6 -> 12), tsa precheck (7 -> 13), foreign transaction (4 -> 8)
  - https://creditcards.chase.com/travel-credit-cards/ihg-rewards-club/premier-select

### Never confirmed against an issuer source (22)

- **#7 Citi Custom Cash** (Citi) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#12 Capital One Venture X** (Capital One) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#17 Discover it Cash Back** (Capital One / Discover) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#45 Bilt Mastercard** (Wells Fargo / Bilt) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#64 Hawaiian Airlines World Elite Mastercard** (Barclays / Hawaiian Airlines) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#65 AAdvantage Aviator Red World Elite** (Barclays / American Airlines) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#67 US Bank Altitude Reserve** (US Bank) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#70 Discover it Student Cash Back** (Capital One / Discover) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#71 Discover it Secured Cash Back** (Capital One / Discover) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#77 Capital One Walmart Rewards (legacy)** (Capital One / Walmart) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#88 American Express Classic Green Card** (American Express) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#109 Wells Fargo Attune** (Wells Fargo) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#112 U.S. Bank Shopper Cash Rewards Visa Signature** (U.S. Bank) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#115 U.S. Bank Business Leverage Visa Signature** (U.S. Bank) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#118 Navy Federal Visa Signature Flagship Rewards** (Navy Federal Credit Union) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#122 Hawaiian Airlines Business Mastercard** (Barclays / Hawaiian Airlines) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#133 Wells Fargo One Key+ Card** (Wells Fargo) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#143 PenFed Pathfinder Rewards Visa Signature** (PenFed Credit Union) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#165 MyLowe's Pro Rewards American Express** (Lowe's / Synchrony) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#166 Capital One Spark 2X Miles** (Capital One) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#167 Capital One Spark 1.5X Miles Select** (Capital One) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.
- **#179 OCBC 365 Credit Card** (OCBC Singapore) — 🟡 Medium
  - dataConfidence is "needs-review" — these rules were never confirmed against an issuer source.

### Source page not machine-readable (3)

- **#130 Alliant Cashback Visa Signature** (Alliant Credit Union) — ⚪ Low
  - Source page returns HTTP 403; automated checks cannot cover this card.
  - https://www.alliantcreditunion.org/credit-cards/visa-signature-card
- **#141 PenFed Power Cash Rewards Visa Signature** (PenFed Credit Union) — ⚪ Low
  - Source page returns HTTP 403; automated checks cannot cover this card.
  - https://www.penfed.org/credit-cards/power-cash-rewards-visa
- **#142 PenFed Platinum Rewards Visa Signature** (PenFed Credit Union) — ⚪ Low
  - Source page returns HTTP 403; automated checks cannot cover this card.
  - https://www.penfed.org/credit-cards/platinum-rewards-visa

### Past the review budget (36)

- **#19 Wells Fargo Active Cash** (Wells Fargo) — 🟡 Medium
  - Last reviewed 2026-05-17 (204 days ago); review budget is 90 days.
- **#59 Hilton Honors American Express** (American Express / Hilton) — 🟡 Medium
  - Last reviewed 2026-05-17 (204 days ago); review budget is 90 days.
- **#61 Citi / AAdvantage MileUp** (Citi / American Airlines) — 🟡 Medium
  - Last reviewed 2026-05-19 (202 days ago); review budget is 90 days.
- **#76 Target Circle Credit Card** (TD Bank / Target) — 🟡 Medium
  - Last reviewed 2026-05-17 (204 days ago); review budget is 90 days.
- **#82 BMO eclipse Visa Infinite** (BMO) — 🟡 Medium
  - Last reviewed 2026-05-17 (204 days ago); review budget is 90 days.
- **#89 American Express Blue Business Cash** (American Express) — 🟡 Medium
  - Last reviewed 2026-05-21 (200 days ago); review budget is 90 days.
- **#90 American Express Blue Business Plus** (American Express) — 🟡 Medium
  - Last reviewed 2026-05-21 (200 days ago); review budget is 90 days.
- **#92 Chase Slate Credit Card** (Chase) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#101 Citi Simplicity Card** (Citi) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#102 Citi Diamond Preferred Card** (Citi) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#117 Navy Federal More Rewards American Express** (Navy Federal Credit Union) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#127 SoFi Unlimited 2% Credit Card** (SoFi) — 🟡 Medium
  - Last reviewed 2026-05-19 (202 days ago); review budget is 90 days.
- **#128 SoFi Everyday Cash Rewards Credit Card** (SoFi) — 🟡 Medium
  - Last reviewed 2026-05-19 (202 days ago); review budget is 90 days.
- **#129 Venmo Visa Signature Credit Card** (Venmo / Synchrony) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#130 Alliant Cashback Visa Signature** (Alliant Credit Union) — 🟡 Medium
  - Last reviewed 2026-05-19 (202 days ago); review budget is 90 days.
- **#131 Wells Fargo Signify Business Cash** (Wells Fargo) — 🟡 Medium
  - Last reviewed 2026-05-19 (202 days ago); review budget is 90 days.
- **#136 Verizon Visa Card** (Verizon / Synchrony) — 🟡 Medium
  - Last reviewed 2026-05-21 (200 days ago); review budget is 90 days.
- **#139 FNBO Evergreen Rewards Visa** (FNBO) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#140 FNBO Getaway** (FNBO) — 🟡 Medium
  - Last reviewed 2026-05-19 (202 days ago); review budget is 90 days.
- **#141 PenFed Power Cash Rewards Visa Signature** (PenFed Credit Union) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#142 PenFed Platinum Rewards Visa Signature** (PenFed Credit Union) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#145 TD Clear Visa Platinum** (TD Bank) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#149 Bread Cashback American Express** (Bread Financial / Comenity Capital Bank) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#151 American Express Business Green Rewards** (American Express) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#157 Capital One Spark 1% Classic** (Capital One) — 🟡 Medium
  - Last reviewed 2026-05-18 (203 days ago); review budget is 90 days.
- **#161 Bank of America Business Advantage Unlimited Cash Rewards** (Bank of America) — 🟡 Medium
  - Last reviewed 2026-05-19 (202 days ago); review budget is 90 days.
- **#169 BECU Cash Back Visa** (BECU) — 🟡 Medium
  - Last reviewed 2026-05-19 (202 days ago); review budget is 90 days.
- **#170 BECU Low Rate Visa** (BECU) — 🟡 Medium
  - Last reviewed 2026-05-19 (202 days ago); review budget is 90 days.
- **#7 Citi Custom Cash** (Citi) — ⚪ Low
  - Last reviewed 2026-08-06 (123 days ago); review budget is 90 days.
- **#65 AAdvantage Aviator Red World Elite** (Barclays / American Airlines) — ⚪ Low
  - Last reviewed 2026-08-06 (123 days ago); review budget is 90 days.
- **#77 Capital One Walmart Rewards (legacy)** (Capital One / Walmart) — ⚪ Low
  - Last reviewed 2026-08-06 (123 days ago); review budget is 90 days.
- **#107 Bank of America Customized Cash Rewards Secured** (Bank of America) — ⚪ Low
  - Last reviewed 2026-08-07 (122 days ago); review budget is 90 days.
- **#109 Wells Fargo Attune** (Wells Fargo) — ⚪ Low
  - Last reviewed 2026-08-06 (123 days ago); review budget is 90 days.
- **#112 U.S. Bank Shopper Cash Rewards Visa Signature** (U.S. Bank) — ⚪ Low
  - Last reviewed 2026-08-06 (123 days ago); review budget is 90 days.
- **#166 Capital One Spark 2X Miles** (Capital One) — ⚪ Low
  - Last reviewed 2026-08-06 (123 days ago); review budget is 90 days.
- **#167 Capital One Spark 1.5X Miles Select** (Capital One) — ⚪ Low
  - Last reviewed 2026-08-06 (123 days ago); review budget is 90 days.
