# L2 listings changelog

## 2026-12-26 (America/Chicago) — daily update

Daily pass one day after Dec 25. Local main was at 94437c5 (the Dec 25 update). Rules unchanged: January 2027 move, 2+ BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory monthly fees and garage charges ($2,100 baseline; anything $2,101–$2,200 is flagged), community parking garage for apartments, private/attached garage for townhomes (townhomes kept to about $2,100–$2,200 unless clearly labeled; Downtown Dallas, Bishop Arts/Oak Cliff, and White Rock Lake prioritized first), actual unit rows instead of "starting at" rents, Plano excluded. Dec 15 standing rule applied: apartment prices taken only from the property's own website or official availability page; HAR/MLS listings used for individually owned townhomes.

Sources: HAR rental results (first page per ZIP, newest first, through the web fetcher) for all 22 ZIPs (priority townhome ZIPs 75208, 75203, 75202, 75214, 75218, 75226 first, then 75201, 75204, 75206, 75207, 75219, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063, 75067, 76051), plus Fort Worth ZIPs 76102, 76103, 76104, 76107, 76109 and 76110, and 75235 (Medical District / Maple Ave). 1,482 rows parsed (the 75235 page returned full results today; the Dec 25 copy was incomplete). Compared with the Dec 25 sweep, the only new address outside 75235 is 3001 Maple Ave #1025 (75201, townhouse condo, 3BR 1,902 sf, $6,200), which is over range. No price changes vs Dec 25. Craigslist townhome and apartment searches (townhome/townhouse queries and Bishop Arts, Downtown, Oak Cliff, Deep Ellum and White Rock queries, plus a Fort Worth radius search) were checked against prior runs. Web searches covered gyms and independent supplement stores.

**Added: 1 gym (Vigor Active, downtown Fort Worth). No housing card and no supplement store added.** Nothing removed or changed. L2 stays **59**. Gyms go from 113 to **114** (70 chain, 44 independent). Supplement stores stay **64**. `housing-photos.js` unchanged.

### Added — gyms (1)
- **Vigor Active** (615 Commerce St, Fort Worth 76102, downtown, ground floor of the 777 Main parking garage next to Bass Hall). Evidence: official site vigoractive.net (home and /about, checked Dec 26, 2026) and the Downtown Fort Worth Inc. listing give the same address and describe a locally family owned club open to the public, with a 15,000+ sq ft floor, 100+ Hammer Strength and Life Fitness strength machines, 30+ cardio machines, free weights, a platform/TRX/rack performance center, included group classes, infrared saunas and towel service. Month-to-month memberships; prices not posted online. Hours Mon–Thu 5 AM–9 PM, Fri 5 AM–8 PM, Sat 8 AM–3 PM, Sun noon–5 PM. Complimentary 3-hour garage parking. Pin: Esri PointAddress for 615 Commerce St (score 100), 32.7542325, -97.32974. Straight-line: Montage Southside about 0.8 mi. Not previously mapped or logged. Not a new opening claim.

### Checked and not added (housing)
- **New 75235 HAR rows in range:** 2268 Colony Ct (townhouse condo, 2BR 1,148 sf, $1,645): Coldwell Banker MLS page lists parking as Outside, On Street, Unassigned, so no private garage. 4906 N Hall St (Westbury Park townhouse condo, 2BR 1,145 sf, $1,800): HAR lists an assigned detached carport and Garage 0. 2403 Stutz Dr #4 (townhouse condo, 2BR 1,571 sf, $2,400, two-car garage) is above the roughly $2,100–$2,200 townhome range. Other new 75235 rows are single-family, 1BR, under 1,100 sf or over range (for example 2232 Empire Central Dr #203, Aviata West Love, already logged Dec 25 with no community parking garage).
- **Priority townhomes (Downtown, Bishop Arts/Oak Cliff, White Rock/Lakewood):** no new in-range townhome rows. 427 W 10th St #303 (mapped) shows $2,245; 427 W 10th St #601 $2,500, 1583 Fiji St $2,450, 1596 Fiji St $2,500, 1038 Kings Hwy #1 $2,500, 10030 Garland Rd #0203 $2,299 and 4703 Columbia Ave #104 (mapped) $2,200 are unchanged or over range.
- **Craigslist:** "6 WEEKS FREE! 2BR Townhome w/ Attached 2-Car Garage" (North Dallas, posted Dec 25, 2/2.5, 1,208 sf, $1,799, pin 32.8999, -96.7897 near Forest Lane / North Dallas): the post names no property or address and gives only the Craigslist price, so the community and an official price could not be verified; far from the priority townhome areas. Not added. "An Upscale and Trendy Apartment in Dallas - 4 WEEKS FREE" (Downtown, posted Dec 25, 2BR, $2,299, no sq ft given) is over the $2,200 apartment cap. 8001 N Stemmons Fwy #2226 (2BR 1,300 sf, $2,420) is over the cap. Other new posts were over range (Downtown high-rises $2,429–$2,599, 3BR townhomes at $2,475, Oak Lawn townhome $2,570), outside scope, or subsidized communities.

### Gyms and supplement stores
- Gym candidates: UNION Cycle + Strength (201 Lipscomb St, Fort Worth Near Southside) is a boutique cycling and strength class studio (Fort Worth Magazine, May 2025), not a full gym of the mapped standard. Other gym search results were already mapped or already logged as outside scope (Crunch Golden Triangle).
- Supplement candidates: Fox Nutrition (official page lists Marine Creek, 6336 Cromwell-Marine Creek Rd, 76179, and Westcliff, 3584 South Hills Ave, 76109, inside Fox Fitness locations) mentions pre-workouts only generically, with no evidence of a strong OTC pre-workout selection. Marine Creek is outside the mapped Fort Worth cores. Xtreme Supplement Depot was already logged with conflicting addresses and no official product evidence. Other results were already mapped or reviewed (Alpha Fuel Nutrition, Ultimate Sport Nutrition, LUXX). None added.

### Notes
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-25 (America/Chicago) — daily update

Daily pass on Christmas Day, one day after Dec 24. `git pull` showed local main up to date at f075f73 (the Dec 24 update). Rules unchanged: January 2027 move, 2+ BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory monthly fees and garage charges ($2,100 baseline; anything $2,101–$2,200 is flagged), community parking garage for apartments, private/attached garage for townhomes (townhomes kept to about $2,100–$2,200 unless clearly labeled; Downtown Dallas, Bishop Arts/Oak Cliff, and White Rock Lake prioritized first), actual unit rows instead of "starting at" rents, Plano excluded. Dec 15 standing rule applied: apartment prices taken only from the property's own website or official availability page; HAR/MLS listings used for individually owned townhomes.

Sources: HAR rental results (first page per ZIP, newest first, through the web fetcher) for all 22 ZIPs (priority townhome ZIPs 75208, 75203, 75202, 75214, 75218, 75226 first, then 75201, 75204, 75206, 75207, 75219, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063, 75067, 76051), plus Fort Worth ZIPs 76102, 76103, 76104, 76107, 76109 and 76110, and 75235 (Medical District / Maple Ave). 1,054 rows parsed for the 22 ZIPs (167 in range: 2+ BR, >=1,100 sf, $1,400–$2,450; 90 non-Single-Family) and 378 Fort Worth rows. 5 addresses were new vs the Dec 24 sweep; none is in range. Price changes vs Dec 24 were checked: none moved a qualifying apartment or townhome into range. Craigslist townhome and apartment posts (townhome/townhouse queries and Bishop Arts, Downtown, Oak Cliff, Cedars, Deep Ellum and White Rock queries) were checked. Official sites rechecked: Main 3 Downtown, Manor House, The Drake White Rock, Parkview Turtle Creek, and Fort Worth communities The Cooper and The Depot. Web searches covered gyms and independent supplement stores, plus the local OSM extract.

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **59**. Gyms stay **113** (70 chain, 43 independent). Supplement stores stay **64**. `housing-photos.js` unchanged.

### Checked and not added (housing)
- **New HAR rows (5 vs Dec 24):** 4515 Lafayette St #2 (75204, townhouse condo, 2BR 1,670 sf, $3,100) and 5702 Hudson St #6 (75206, townhouse condo, 2BR 1,235 sf, $2,950) are over the townhome range; 3102 Kings Rd #1211 (75219, townhouse condo, 2BR 942 sf, $1,800) is under 1,100 sf; 714 and 716 Peach Ct (Grapevine 76051, multi-family, 2BR 1,087 sf, $2,400) are under 1,100 sf. Price changes: 3420 Umyousef Ct (Irving, $4,200 to $4,000) and 2518 Carter Ave (Fort Worth, $1,850 to $1,825) are single-family houses.
- **Priority townhomes (Downtown, Bishop Arts/Oak Cliff, White Rock/Lakewood):** no new in-range townhome rows; existing in-range rows (427 W 10th St #303 mapped, 427 W 10th St #601 $2,500, 1583 Fiji St $2,450, 10030 Garland Rd #0203 $2,299 in mapped Eastlake Residences, 4703 Columbia Ave #104 mapped) are unchanged.
- **Craigslist posts:**
  - **6418 Maple Ave #307** (75235, Medical District; "6418 Maple", official site 6418maple.com): 2/2, 1,110 sf, posted $1,999, available Jan 15, 2027. The official floor-plan page lists B2 (1,108 sf) and B3 (1,101 sf) as "Call for Pricing", so there is no official price. The official amenities list "Covered Parking", not a community parking garage. Photos show a new boutique building with ground-level garage doors. Not added.
  - **Aviata West Love** (2232 Empire Central Dr #203, 75235; official site aviatawestlove.com): B1 2/2, 1,288 sf, $1,977 total monthly leasing price (base $1,857); B1.1 $2,098 total, dated 1-6-2027. The mandatory Hospitality Convenience Package is $120/mo. The official amenities list "Covered Parking", and the MLS listing says detached carport, so no community parking garage. Not added.
  - **Axis Kessler Park** (2400 Fort Worth Ave, 75211; official site axiskesslerpark.com): B1 2/2, 1,138 sf, #2301 (Building 2, Floor 3) $1,792.15 total monthly leasing price (base $1,760), available now; "Income restrictions apply." The official site flags "Attached Garage!" only on the G plans, and the amenities page lists no parking garage. Esri World Imagery shows surface parking lots around the buildings, no community parking garage. Not added.
  - **5815 Phoenix Dr** (75231, Midtown Park area): townhome, 2/2, 1,100 sf, $1,750 (January rent special $699), available Jan 1, 2027, attached 2-car garage per post; the post's property type says Single Family. The 14 photos show older finishes (dark cabinets, patterned tile counters and floors, dated baths), below the reference listings. Not added.
  - **Design District Townhouse #430** (Craigslist pin is in Oak Lawn): 2/2.5, 1,558 sf, $2,245, attached 2-car garage, 4 weeks free. Above the roughly $2,100–$2,200 townhome range used for this pass. Not added.
  - Already mapped or out of scope: 9215 Garland Rd #0221 (Reserve at White Rock, mapped), 7927 Forest Lane #1007 (75 West, mapped), 13907 Montfort Dr (Galleria/Far North Dallas, $2,150), 5616 Preston Oaks Rd #605 (already on the older THG layer), Bishop Arts "Garage Apt" (440 sf).
- **Fort Worth HAR apartments (small buildings, not in this log before):** 209 Wimberly St 2-301 (parking lot, unassigned), 1216 College Ave #104 (parking lot / on street) and 801 W Vickery Blvd #301 (Magnolia Lofts on Vickery; HAR garage spaces 0) have no community parking garage per the HAR listings. 708 Skyline Bluff Ct (townhouse condo, $2,425) is Under Contract and over the townhome range.
- **Official sites rechecked:** Main 3 Downtown B2 (Flats) 1,100 sf from $1,794, available 1/3/2027, still not added because a community parking garage is unverified (Dec 22 finding). Manor House Suite 2B.1 #410 "Starting at $1,770", still Available Feb 01. The Drake White Rock: all 2BR plans "No units available right now". Parkview Turtle Creek: 2BR from $4,349. The Cooper: B3 and TH2 "Call for details". The Depot: C1 Loft from $1,871.50 total, available 3/6/2027; C2 Loft from $2,280.50, over the cap; B1/B2 under 1,100 sf.

### Gyms and supplement stores
- Gym candidates: EōS Fitness Addison (3854 Belt Line Rd) now shows 24/7 hours on its official page, but it is already mapped. Gold's Gym North Dallas is already mapped (renovation filing). Crunch Golden Triangle (Fort Worth 76244) was already logged as outside the mapped area. Crunch Lewisville is still planned. Planet Fitness Duncanville and Crunch McKinney are outside scope. Body Machine Fitness Uptown is already reviewed. Perspire-list gyms were already mapped or reviewed as studios. None added.
- Supplement candidates: One Stop Nutrition Highland Village, Precision Sports Nutrition, Nutrishop, Xtreme Supplement Depot, Redefined Physique and Sculpt Fly were already reviewed. OSM supplement candidates are in Mesquite or already reviewed. Search results otherwise returned mapped stores, IV hydration bars or grocers. None added.

### Notes
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-24 (America/Chicago) — daily update

Daily pass one day after Dec 23. `git pull` showed local main up to date at 2e5f6a2 (the Dec 23 update). Rules unchanged: January 2027 move, 2+ BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory monthly fees and garage charges ($2,100 baseline; anything $2,101–$2,200 is flagged), community parking garage for apartments, private/attached garage for townhomes (Downtown Dallas, Bishop Arts, and White Rock Lake prioritized first), actual unit rows instead of "starting at" rents, Plano excluded. Dec 15 standing rule applied: apartment prices taken only from the property's own website or official availability page; HAR/MLS listings used for individually owned townhomes.

Sources: HAR rental results (first page per ZIP, newest first, through the web fetcher) for all 22 ZIPs (priority townhome ZIPs 75208, 75203, 75202, 75214, 75218, 75226 first, then 75201, 75204, 75206, 75207, 75219, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063, 75067, 76051), plus Fort Worth ZIPs 76102, 76103, 76104, 76107, 76109 and 76110. 1,099 rows parsed for the 22 ZIPs (175 in range: 2+ BR, >=1,100 sf, $1,400–$2,450; 95 non-Single-Family) and 337 Fort Worth rows. 9 rows were new vs the Dec 23 sweep; 1 of them is in range and it is a single-family house. Price changes vs Dec 23 were checked: none moved a qualifying apartment or townhome into range. Official sites rechecked: Parkview Turtle Creek, Manor House, Main 3 Downtown, The Drake White Rock, and Fort Worth communities The Cooper and The Depot; Victoria Row townhomes (Cedars). Craigslist townhome posts surfaced by web search were checked. Web searches and the local OSM extract covered gyms and independent supplement stores.

**Added: 2 gyms (Amped Fitness Fort Worth — La Gran Plaza, and Amped Fitness Fort Worth — Hulen Bend), both chain-layer entries. No housing or supplement store added.** Nothing removed or changed. L2 stays **59**. Gyms go from 111 to **113** (68 → 70 chain, 43 independent). Supplement stores stay **64**. `housing-photos.js` unchanged.

### Added (gyms, "Chain walk-in gyms" layer, chain:true)
1. **Amped Fitness (Fort Worth — La Gran Plaza)** (`4200 S Freeway Ste 1725, Fort Worth 76115`):
   - Official site (`ampedfitness.com/location/gym-in-la-gran-tx/`, Dec 24, 2026): listed at 4200 South Fwy; the La Gran Plaza mall directory lists Suite #1725 and store hours "Open 24/7" every day (the official page's hours field was blank). Described as a 50,000+ sq ft gym: strength equipment, free weights, cardio, functional area, dry sauna, locker rooms, recovery zone, group classes.
   - Pricing: memberships "starting at $14.99/mo". The La Gran join page rendered Basic $14.99/mo, VIP $24.99/mo, Revamped $29.99/mo (normally $39.99/mo); $50 enrollment fee shown waived; month-to-month.
   - Pin: Esri PointAddress `32.686807062797, -97.32477281118` (score 100); Nominatim reverse geocode names La Gran Plaza, 4200 South Freeway. About 1.3 mi straight-line from The Castle MetroFlex Gym (Fort Worth).
   - Reason added: large 24/7 full-service chain gym in Fort Worth, open per the mall directory, not previously mapped or reviewed; comparable to chain entries such as CLUB4 Fitness (Coppell).
2. **Amped Fitness (Fort Worth — Hulen Bend)** (`6242 Hulen Bend Blvd, Fort Worth 76132`):
   - Official site (`ampedfitness.com/location/gym-in-hulen-tx/`, Dec 24, 2026): 6242 Hulen Bend Blvd, (682) 224-2133, hours "Open 24 Hours". Same 50,000+ sq ft format and amenities as above.
   - Official join page (`join-hulen`): Basic $14.99/mo, VIP $24.99/mo, Revamped $29.99/mo (normally $39.99/mo); $50 enrollment fee shown waived; 24/7 club access; month-to-month.
   - Pin: Esri PointAddress `32.661935273866, -97.404462163059` (score 100), reverse geocode matches. About 0.9 mi straight-line from Absolute Recomp Fort Worth.
   - Reason added: large 24/7 full-service chain gym in southwest Fort Worth, open per its official page, not previously mapped or reviewed.
   - Neither entry claims a new opening.

### Checked and not added (housing)
- **New HAR rows (9 vs Dec 23):** 3420 Umyousef Ct (Irving, $4,200), 1141 Timberlake Ln (Lewisville, $3,250) and 646 Harter Rd (75218, $3,850) are single-family houses; 2100 N Fitzhugh Ave F (75204, townhouse condo, 2BR 1,394 sf, $2,600) is over the townhome range; 5813 Llano Ave (1BR), 4927 San Jacinto St #105 (1BR), 4926 Reiger Ave B (studio) and 4033 Gilbert Ave #105 (1BR) are under 2BR; **914 E Hattie St** (Fort Worth 76104, $1,580, 3BR 1,278 sf) is a single-family house.
- **Parkview Turtle Creek** (2555 Turtle Creek Blvd): official floor plans loaded today (headless browser). 2BR plans start at $4,349/mo (B1, 1,230 sf). Over the cap.
- **Manor House** (1222 Commerce St): Suite 2B.1 #410 "Starting at $1,770", still **Available Feb 01**. Not added.
- **Main 3 Downtown** (1407 Main St): B2 (Flats) now 1 available, #14-0401, $1,794–$2,012, available 1/3/2027. Still not added: community parking garage unverified (Dec 22 finding).
- **The Drake White Rock** (7450 Coronado Ave): official floor plans show "Rent: Call for details" for all plans, so no official price. Not added.
- **The Cooper** (Fort Worth): B3 and TH2 still "Call for details". **The Depot** (Fort Worth): C1 Loft from $1,871.50 total monthly leasing price unchanged (next availability previously 3/6/2027); C2 Loft from $2,280.50 over the cap.
- **Victoria Row** townhomes (1110 Parker St, Cedars 75215; official site): 2BR from $2,799 total monthly leasing price. Over the cap.
- **Craigslist townhome posts:** 9215 Garland Rd #0221 (Reserve at White Rock, already mapped; a unit in a mapped community, same handling as Dec 14); 9215 Garland Rd #0313 TH is 1BR; 629 N Tyler St #108 (Bishop Arts, $2,750) already logged as over the townhome ceiling.
- **Priority townhomes:** no new in-range townhome rows in the priority ZIPs; existing in-range rows (427 W 10th St #303 mapped, 427 W 10th St #601 $2,500, 1583 Fiji St $2,450, 10030 Garland Rd #0203, 4703 Columbia Ave #104 mapped) are unchanged.

### Gyms and supplement stores
- Gym candidates: Gold's Gym North Dallas (14060 N Dallas Pkwy) is already mapped; Planet Fitness Duncanville and Davis Gym (Keller) are outside scope; Bishop Arts Fitness is a coaching facility already reviewed. None other added.
- Supplement candidates: **Xtreme Supplement Depot** (MapQuest lists 5811 Camp Bowie Blvd, Fort Worth 76107, as open; other directories list 3300 Western Center Blvd, 76137; the official site did not load) has no official page evidence of a strong OTC pre-workout selection and conflicting addresses. **Olympia Sports Supplements** (2831 W 7th St, Fort Worth) shows an old post saying it dissolved. OSM candidates Nutrizone (Mesquite, a smoothie/Herbalife shop) and New You Fitness Nutrition (Mesquite) are outside scope or not supplement stores. None added.

### Notes
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-23 (America/Chicago) — daily update

Daily pass one day after Dec 22. `git pull` showed local main up to date at cc79509 (the Dec 22 changelog-only update). Rules unchanged: January 2027 move, 2+ BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory monthly fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (modestly over $2,200 allowed per earlier practice, up to about $2,400, flagged; Downtown Dallas, Bishop Arts, and White Rock Lake prioritized first), actual unit rows instead of "starting at" rents, Plano excluded. Dec 15 standing rule applied: apartment prices taken only from the property's own website or official availability page; HAR/MLS listings used for townhomes.

Sources: HAR rental results (first page per ZIP, newest first, through the web fetcher; direct requests and headless Chrome got 403) for all 22 ZIPs (priority townhome ZIPs 75208, 75203, 75202, 75214, 75218, 75226 first, then 75201, 75204, 75206, 75207, 75219, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063, 75067, 76051), plus Fort Worth ZIPs 76102, 76103, 76104, 76107, 76109 and 76110. 1,099 total rows parsed for the 22 ZIPs (176 in-range: 2+ BR, >=1,100 sf, $1,400–$2,450; 95 non-Single-Family). 14 rows were new vs the Dec 22 sweep; none of them is in range (all over $2,450, under 1,100 sf, 1BR, or single-family). 337 Fort Worth rows parsed. Official sites rechecked: Main 3 Downtown, Manor House, The Drake White Rock, Parkview Turtle Creek, and Fort Worth communities The Cooper, The Depot, Deco 969. Web searches covered priority-area townhomes, Fort Worth apartments/townhomes, new gyms and independent supplement stores (plus the local OSM extract).

**Added: 1 housing (427 W 10th St #303, L2). No gym or supplement store added.** Nothing removed or changed. L2 goes from 58 to **59**. Gyms stay **111**. Supplement stores stay **64**. `housing-photos.js` updated with `L2|427 W 10th St #303` (source-listing link only; MLS photos not used).

### Added (housing, L2 orange layer)
1. **427 W 10th St #303** (`427 W 10th St #303, Dallas 75208`, Bishop Arts District / North Oak Cliff; Bishop Arts 10th Street Condominiums, built 2018):
   - HAR/NTREIS MLS 21386877 (checked Dec 23, 2026; corroborated on Coldwell Banker's MLS page): townhouse condo, 2 bed / 2.5 bath, **1,585 sf**, **$2,245/mo**, For Rent Active. Price reduced Dec 21, 2026 from $2,495 (listed Sep 15 at $2,750). Earlier passes logged it only at $2,495 as over the ~$2,400 ceiling, so it was re-evaluated after the reduction.
   - Price: $45 over the $2,200 apartment cap, $145 over the $2,100 baseline; within the ~$2,400 townhome ceiling used for priority-area townhomes in earlier entries (e.g. 2080 Kelly Ave #108 at $2,395). No monthly fees listed. Tenant pays all utilities, grounds care, insurance and pest control. Special: $300 off the 2nd full month (face rent used). Deposit $2,245; application $95.
   - Garage: HAR "Garages 2 / Attached"; MLS parking attached garage, 2 spaces.
   - Availability: MLS available date Sep 15, 2026, still active; January 2027 start not confirmed.
   - Quality: 13 MLS photos inspected. Bright open living/dining, wood-look plank floors, dark flat-panel kitchen with dark quartz counters and island, stainless appliances, large windows, modern exterior with ground-level garage doors. Clean, updated, comparable to reference listings.
   - Pets: 1 pet with owner approval, no cats; assistance animals not addressed separately.
   - Walkability: Walk Score 93 (walkscore.com). Luxx Sports Nutrition about 0.2 mi, Anytime Fitness Bishop Arts about 0.3 mi straight-line.
   - Reason added: priority-area newer townhome with attached 2-car garage, well over 1,100 sf, price modestly over $2,200 after a reduction, good condition in photos, very walkable.
   - Pin: Esri PointAddress for 427 W 10th St, `32.745421795522, -96.829654209702` (score 100).

### Checked and not added (housing)
- **New HAR rows (14 vs Dec 22):** 2607 Calvin St #2 ($3,490), 2305 Worthington St #119 ($3,500), 2840 Lee St ($3,349), 2852 Lee St ($3,795), 3225 Turtle Creek Blvd #809 ($2,950), 3701 Turtle Creek Blvd 10H ($3,500, 1,083 sf) are over budget; 7151 Gaston Ave #907 (992 sf) and 4926 Reiger Ave F (573 sf) are under 1,100 sf; 2802 Greenville Ave C and 2200 Victory Ave #1501 are 1BR; 817 Calcot Dr, 572 Courtyard Ln, 336 W College St and 5530 Anita St are single-family houses.
- **Priority townhomes (Downtown, Bishop Arts/Oak Cliff, White Rock/Lakewood):** besides 427 W 10th #303, in-range priority rows were already logged or mapped (427 W 10th St #601 $2,500, 1583 Fiji St $2,450, 10030 Garland Rd #0203 $2,299 in mapped Eastlake Residences, 4703 Columbia Ave #104 already mapped).
- **Fort Worth HAR townhomes:** 1320 May St #200 (76104, 2/2.5, 1,260 sf, $1,945) has one assigned carport, no garage. 3261 Donnelly Cir #706 (76107, 2/2.5, 1,206 sf, $1,900) has a carport. 3025 Hulen Ct (76109, 2/2, 1,184 sf, $2,050, 1975) has an attached carport. 4415 Bellaire Dr S 201S (76109, 2/1.5, 1,101 sf, $1,825, 1972) has a carport. 3636 Dexter Ave #3634 (76107, 3BR, $1,735, 1981) has carports. 1112 Galveston Ave #3 (76104, $2,450) is at the top of the townhome window. **1705 Ash Crescent St** (76104, Morningside/east side, 3BR, 1,589 sf, $1,900, 2022, attached 1-car garage): photos show builder-grade finishes (dark builder cabinets, laminate floors, carpeted upstairs, basic baths), below the reference listings, and it is a 3BR outside the walkable core areas. Not added.
- **Fort Worth apartments on official sites:** **The Cooper** (1001 W Rosedale St) shows B3 (1,283 sf) and TH2 (1,603 sf) as "Call for details", so no official price. **The Depot** (555 Elm St): C1 Loft 1,168 sf from $1,871.50 total is next available 3/6/2027 (after January); C2 Loft from $2,280.50 is over the cap; B1/B2 are under 1,100 sf. **Deco 969** (969 Commerce St): 2BR from $3,826. Over the cap.
- **Main 3 Downtown** (1407 Main St): official floor plans still show B2 (Flats) 1,100 sf from $1,802, available 1/3/2027. Still not added: community parking garage unverified (Dec 22 finding).
- **Manor House** (1222 Commerce St): Suite 2B.1 #410 now "Starting at $1,770", still **Available Feb 01**. Not added.
- **The Drake White Rock** (7450 Coronado Ave): all plans still "No units available right now".
- **Parkview Turtle Creek** (2555 Turtle Creek Blvd): official floor-plan page returned a Cloudflare security check (403) again, so no official 2BR price was read. Not added.

### Gyms and supplement stores
- Gym candidates: Oak Cliff list rechecked (Planet Fitness 12th St, Anytime Fitness Bishop Arts, Colaw already mapped; Inspire Fitness Dallas is group/personal training, already reviewed). New-gym results were planned openings (EōS southwest Fort Worth 2027, Crunch Fort Worth ~Jul 2027) or already mapped Fort Worth gyms. OSM fitness centres not near mapped gyms were studios, boxing gyms or already in the studios layer. None added.
- Supplement candidates: Minor's Sports Supplements (615 Commerce St, Fort Worth) is marked closed on MapQuest. Great Earth Vitamins (official site lists 68 Brooks Lane, Sadler TX; directories list 5403 Arapaho Rd, Dallas) is a vitamin store with no evidence of a strong OTC pre-workout selection and conflicting addresses. Other results were chains or mapped stores. None added.

### Notes
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-22 (America/Chicago) — daily update

Daily pass one day after Dec 21. `git pull --ff-only` fast-forwarded local main from 1a05f28 to 12322b4 (the Dec 19, Dec 20 and Dec 21 updates). Rules unchanged: January 2027 move, 2+ BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory monthly fees and garage charges ($2,100 baseline; anything between is flagged), community parking garage for apartments, private/attached garage for townhomes (default up to $2,100; Downtown Dallas, Bishop Arts, and White Rock Lake prioritized first), actual unit rows instead of "starting at" rents, pets allowed, Plano excluded. Dec 15 standing rule applied: apartment prices taken only from the property's own website or official availability page (never aggregators).

Sources: HAR rental results (first page per ZIP, newest first, through the jina reader; direct requests got 403) for all 22 ZIPs (priority townhome ZIPs 75208, 75203, 75202, 75214, 75218, 75226 first, then 75201, 75204, 75206, 75207, 75219, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063, 75067, 76051). 1,104 total rows parsed (176 in-range: 2+ BR, >=1,100 sf, $1,400–$2,450; 95 non-Single-Family; 8 unseen vs prior saved sweeps, index.html and this changelog). Official sites checked: Main 3 Downtown, Manor House, Bishop Arts portfolio (bishoparts.com SightMap), The Drake White Rock. Web searches covered new lease-ups, priority-area townhomes, new/unmapped gyms and independent supplement stores (including the local OSM extract).

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **58**. Gyms stay **111**. Supplement stores stay **64**. `housing-photos.js` unchanged.

### Checked and not added (housing)
- **New HAR rows (8):**
  - **208 Samuel Blvd 3N** (Coppell 75019, Meadowridge Condos, 1984): 2/1.5 townhouse condo, 1,221 sf, $1,995 (+$45/mo water fee per listing). Listing says "two designated parking spaces directly in front of the home" and parking "Assigned"; no garage. Fails the private/attached garage rule. Far-suburban, low priority.
  - **2500 Rockbrook Dr 4C-56** (Lewisville 75067, Brownstones at Vista Ridge, 2012): 3/2.5 townhouse condo, 1,802 sf, $2,250. Over the $2,100 townhome default; also a 3BR in a far suburb (low priority). Not added. (Sister unit 2A-16 at $2,197 was seen in earlier sweeps.)
  - Single-family houses, skipped: 4426 Chapman St (The Colony, $1,995), 5508 Squires Dr (The Colony, $2,100), 1714 Clarendon Dr (Lewisville, $2,450), 528 Timber Way Dr (Lewisville, $2,200), 4507 Monarch St (75204, $2,025), 2905 Harvest Hill Dr (Grapevine, $2,295).
- **Priority townhomes (Downtown, Bishop Arts/Oak Cliff, White Rock/Lakewood):** no new in-range townhome rows appeared in 75201, 75202, 75203, 75208, 75214, 75218 or 75226 today; the rows present were already logged or mapped (e.g. 427 W 10th St #303 $2,245, 1583 Fiji St $2,450, 10030 Garland Rd #0203 $2,299 in the already-mapped Eastlake Residences building, 4703 Columbia Ave #104 already mapped).
- **Main 3 Downtown** (1407 Main St, Dallas 75202; former Third Rail Lofts, three buildings: Flats, Landmark, Tower): official B2 (Flats) page, Dec 22. 2/2, 1,100 sf: **#14-0401** available 1/3/2027 and **#14-0301** available 1/7/2027, each **$1,810–$2,029** depending on lease term/move-in. Official fees page: Amenity Fee $16, Trash $15, Valet Trash $3, Pest Control $3 (= $37/mo), plus "Monthly Resident Parking Permit $100" (whether mandatory not stated). Low end with $37 = $1,847; high end with $37 + $100 = $2,166 (flagged range). Not added: a community parking garage could not be verified from official pages (no garage mentioned on amenities/FAQ/fees) or Esri aerial imagery; the nearest OSM multi-storey garage (access=yes, fee=yes, entrance addressed 1408 Elm St) is a separate public-access structure across the alley, and a locator describes the garage at Elm St with a public elevator. The official cost calculator was blocked by a Cloudflare check, so lease-term pricing and total monthly leasing price were not read. Official gallery photos of Flats units 14-0503 (B3F) and 14-0602 (B1F) show updated finishes (quartz/granite counters, stainless appliances, gray cabinetry, dark stained floors), but none is identified as a B2 (Flats) unit. Pet policy: max 2, 35 lb each, $350 one-time and $20/mo (assistance animals not addressed separately on the pages read).
- **Manor House** (1222 Commerce St, Dallas 75202): official Suite 2B.1 page, 2 bed/1 bath, 1,250 sf, #410 "Starting at $1,760", **Available Feb 01** (after the January 2027 move window). Other 2BR plans at or above 1,100 sf: 2G 1,051 sf and 2H 1,066 sf are under 1,100; 2I 1,520 sf from $2,213. Not added.
- **Bishop Arts portfolio** (bishoparts.com, four Hines communities, official SightMap, Dec 22): every available 2BR is $2,945–$3,342/mo total monthly leasing price ($2,799–$3,172 base), e.g. 152BN-B1 1,100 sf $2,945. Over the cap.
- **The Drake White Rock** (7450 Coronado Ave): official floor plans still show "No units available right now" for all plans. Not added.
- **Parkview Turtle Creek** (2555 Turtle Creek Blvd): official floor-plan page was blocked by a Cloudflare check on this pass, so no official 2BR price was read; not added.

### Gyms and supplement stores
- Gym candidates checked: APE Fitness & Performance (Grapevine) and Optimum Performance Fitness (Addison) are coached/personal-training facilities; Entheos Training Gym (Grapevine) is a transformation/fat-loss program. NXT Rep Fitness is personal training. UFC Gym White Rock (7324 Gaston Ave, OSM) is not on UFC Gym's official locations list, so operating status is not confirmed. Crunch Golden Triangle is in Fort Worth. OSM fitness centres not near mapped gyms were otherwise studios, boxing gyms, hotel gyms or out of area. None added.
- Supplement candidates: Fifth Avenue Nutrition (Garland) is marked closed; Dallas Nutrition (1157 Easton Rd) is tagged as a convenience store; Nutrishop Uptown already reviewed as a franchise. Searches otherwise returned mapped or reviewed stores (GNC, Vitamin Shoppe, Total Nutrition, Alpha Fuel, Luxx, Ultimate Sports Nutrition). None added.

### Notes
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-21 (America/Chicago) — daily update

Daily pass one day after Dec 20. Rules unchanged: January 2027 move, 2+ BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory monthly fees and garage charges ($2,100 baseline; anything between is flagged), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged; Downtown Dallas, Bishop Arts, and White Rock Lake prioritized first), actual unit rows instead of "starting at" rents, pets allowed, Plano excluded. Dec 15 standing rule applied: apartment prices taken only from the property's own website or official availability page (never aggregators).

Sources: HAR rental results (first page per ZIP, newest first) for all 22 ZIPs (priority townhome ZIPs 75208, 75203, 75202, 75214, 75218, 75226 first, then 75201, 75204, 75206, 75207, 75219, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063, 75067, 76051). 1,103 total rows parsed (175 in-range: 2+ BR, >=1,100 sf, $1,400–$2,450; 97 non-Single-Family; 45 unseen vs existing map layers and changelog). Also checked 8 Fort Worth communities on their official websites (Broadstone on Trinity, The Kelley at Samuels Ave, Bexley Clearfork, The George at Clearfork, Mag & May, Burnett Lofts, The Lofts at West 7th, Cityscape Arts), plus unmapped Fort Worth & suburb independent gyms and supplement stores.

**Added: 1 housing (Broadstone on Trinity, L2), 3 gyms (Gym Evolution, Fort Worth Barbell, Westfork Fitness), 1 supplement store (Nutrition Nation — Westworth Village / Fort Worth).** Nothing removed or changed. L2 goes from 57 to **58**. Gyms go from 108 to **111** (68 chain, 43 independent). Supplement stores go from 63 to **64**. `housing-photos.js` updated with `L2|Broadstone on Trinity`.

### Added (housing, L2 orange layer)
1. **Broadstone on Trinity** (`1701 Rogers Rd, Fort Worth 76107`, Trinity Trails / University Park Village edge, near Cultural District & TCU):
   - Official site (`broadstoneontrinity.com/floorplans/torino/` and `/floorplans/rodin/`, Greystar-powered, Dec 21, 2026):
     - **Torino** 2/2, **1,114 sf**: **#1-333** and **#1-338** (Bldg 1 Fl 3, available now) — **$2,080/mo base**, **$2,127/mo* Total Monthly Leasing Price** (15-month lease; includes $47/mo fixed mandatory monthly fees) — **flagged** ($2,101–$2,200).
     - **Rodin** 2/2, **1,385 sf**: **#2-409** (Bldg 1 Fl 4, available now) — **$2,144/mo base**, **$2,191/mo* Total Monthly Leasing Price** (15-month lease; includes $47/mo fixed mandatory monthly fees) — **flagged** ($2,101–$2,200).
     - Confirm 12-month vs 15-month pricing, itemized $47/mo fee breakdown, and Jan 2027 hold with leasing.
   - Parking: Controlled Access Parking Garage verified on official eBrochure (`BroadstoneonTrinity_eBrochure_Final_GS.pdf`) and Esri World Imagery (multi-level wrapped concrete structure); garage fee unstated on site (confirm unreserved parking is $0 before applying).
   - Quality & surroundings: Official gallery photos inspected (`7_img_0021`, `9_img_0027`) — modern two-tone white/matte-black cabinets, white quartz counters, marble-veined tile backsplash, stainless appliances, wood-look plank floors, balcony facing Trinity River greenery. Walk Score 43 (`walkscore.com`); direct Trinity Trails access, 0.2 mi to University Park Village, 0.5 mi to Fort Worth Zoo, 1.1 mi to TCU; 24/7 indoor/outdoor fitness studio, 2 resort pools, bark park & dog spa (no EV chargers or bike storage per FAQ).
   - Pin: Esri PointAddress `32.7257705, -97.3644726` (score 100).

### Added (gyms, D.gyms — independent)
1. **Gym Evolution** (`606 Grace Ave, Fort Worth 76111`, River East) — `gymevolveftw.com`, family-owned 24/7 hardcore bodybuilding/strength gym since 2020; $39.99/mo no contracts; 5 squat racks, dumbbells 10–200 lbs, indoor/outdoor training. Pin: Esri PointAddress `32.7722036, -97.3075554`.
2. **Fort Worth Barbell** (`955 N Sylvania Ave, Fort Worth 76111`) — `barbellfortworth.com`, independent 24/7 bodybuilding/powerlifting gym; $49.99/mo (12-mo + $100 enroll + $20/qtr) or $69.99/mo M2M ($50 enroll + $54.99 annual); powerlifting area, infrared & steam saunas. Pin: Esri PointAddress `32.7771223, -97.3089046`.
3. **Westfork Fitness** (`4648 White Settlement Rd, Fort Worth 76114`, River District) — `westforkfitness.com/gym`, private 24/7 10,000 sf boutique strength gym with capped membership; Official Hammer Strength Certified Training Center, 3 Olympic power racks, 9 bench stations, dumbbells to 150 lbs, cedar saunas, posing room, towel service (rate not posted online; in-person sign-up). Pin: Esri PointAddress `32.7603803, -97.3907865`.

### Added (supplement stores, D.supp — local independent)
1. **Nutrition Nation (Westworth Village / Fort Worth)** (`6530 Hawks Creek Ct Suite 101, Westworth Village 76114`) — `nutrition-nation.com/locations/` & `/products/`, veteran-owned independent DFW supplement store since 2008; Mon–Fri 9a–8p, Sat 10a–6p, Sun 12p–5p; stocks exclusive Inroads Nutrition Over Heat & Bloodshed pre-workouts plus pre-workout powders/tabs/drinks. Pin: Esri Subaddress `32.7579450, -97.4272912`.

### Reviewed and rejected (not added)
- **The Kelley at Samuels Ave** (`769 Samuels Ave, Fort Worth 76102`): surface parking, carports, and individual carriage garages rather than a community parking garage (Esri World Imagery + official FAQ).
- **Bexley Clearfork** (Fort Worth): official amenities confirm surface/detached garages/carports, no community parking garage.
- **The George at Clearfork** (Fort Worth): 2/2 starts at $2,727/mo (over cap).
- **217 Barrington Ln** (Lewisville 75067) & **2521 Rue De Vl** (Irving 75038): HAR townhomes both Under Contract – P (pending).
- **1604 Tribeca Way** (75204) & **1583 Fiji St** (75203): HAR townhomes at $2,450/mo (above ~$2,400 ceiling).
- **5 unseen HAR single-family houses** (5715 Victor St, 813 Leslie Ln, 4425 Jenkins St, 618 Ava Trl, 131 Old Mill Cir): single-family houses, skipped.
- **Flex-It Gym** (`8157 White Settlement Rd, Fort Worth 76108`): official memberships page has unfinished template placeholders (`At [Gym Name]`, `$398`).

## 2026-12-20 (America/Chicago) — daily update

Daily pass one day after Dec 19. Rules unchanged: January 2027 move, 2+ BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory monthly fees and garage charges ($2,100 baseline; anything between is flagged), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged; Downtown Dallas, Bishop Arts, and White Rock Lake prioritized first), actual unit rows instead of "starting at" rents, pets allowed, Plano excluded. Dec 15 standing rule applied: apartment prices taken only from the property's own website or official availability page (never aggregators).

Sources: HAR rental results (first page per ZIP, newest first) for all 22 ZIPs. 1,100 total rows parsed (185 in-range: 2+ BR, >=1,100 sf, $1,500–$2,450), diffed against prior sweeps, index.html, and this changelog. Only 2 rows were new vs prior sweeps, both single-family houses. Also checked Fort Worth communities (Near Southside and West 7th) on their official sites, plus unmapped Fort Worth gyms and supplement stores.

**Added: 1 housing (Montage Southside, L2), 2 gyms (The Castle MetroFlex Gym Fort Worth, Absolute Recomp Fort Worth), 0 supplement stores.** Nothing removed or changed. L2 goes from 56 to **57**. Gyms go from 106 to **108** (68 chain, 40 independent). Supplement stores stay **63**. `housing-photos.js` updated with `L2|Montage Southside`.

### Added (housing, L2 orange layer)
1. **Montage Southside** (`200 W Daggett Ave, Fort Worth 76104`, Near Southside, Fort Worth, near T&P Station and Magnolia Ave):
   - Official site (`montagesouthside.com/floorplans/b1` and SecureCafe RentalOptions calculator, Dec 20, 2026): **B1** 2/2, **1,115 sf**. **#248** (available now) **$2,045/mo base**, **#156** (available now) **$2,060/mo base**, **#348** (available Dec 26, 2026) **$2,120/mo base**, all on a 12-month lease starting **Jan 4, 2027**.
   - Required monthly fees in the official calculator total **$53/mo** ($35 Valet Trash + $10 Package Locker + $5 Pest Control + $3 Trash Admin Fee). Totals: **#248 $2,098/mo**, **#156 $2,113/mo** and **#348 $2,173/mo** (the last two **flagged**: between $2,100 baseline and $2,200 hard cap).
   - Parking: community parking garage (official amenities: "Parking garage w/ optional reserved parking spaces available"; EV stations in the garage). **The garage fee is unstated, not confirmed free**: no parking price is on the official amenities or FAQ pages, no parking line appears in the calculator, and the calculator warns that additional non-optional fees may not be included. Ask the leasing office before applying.
   - Special: official site advertises up to 6 weeks free on select apartment homes. Face rents used, not net-effective.
   - Not used: B2 1,124 sf from $2,261 and B3 1,156 sf from $2,237 (over the cap before fees); B4 and B5 "Call for details".
   - Quality & reviews: official gallery photos inspected (`mont_k1.jpg`) show light wood shaker cabinets, speckled granite counters, white herringbone tile backsplash, stainless appliances and wood-look plank floors. Washer/dryer included. Reviews: VeryApt 8.5/10 (14 reviews); complaints about thin walls/noise, and a Feb 2025 report of garage car thefts with no cameras added.
   - Pets: official policy max 2, $400 fee and $25/mo per pet, breed restrictions.
   - Pin: Esri PointAddress `32.7424638, -97.3266743` (score 100). Walk Score 81 (Very Walkable), five-minute walk to the TRE at T&P Station. About 24.4 mi straight-line from the map's drive-estimate origin (~41 min est.).

### Added (gyms, "Local walk-in gyms" layer, chain:false)
1. **The Castle MetroFlex Gym (Fort Worth)** (`5501 Thelin St #125, Fort Worth 76115`):
   - Official site (`thecastlemetroflex.com` home, about and membership plans pages, Dec 20): family-owned hardcore gym, described as a 50,000 sq ft facility. Hours Mon–Fri 6 AM–10 PM, Sat 10 AM–6 PM, Sun 10 AM–4 PM.
   - Official prices (tax included): auto draft single $32.48, joint $48.71; paid in full 1 year $310/person; day pass $15, week pass $25. No sign-up fee or binding contract per the site.
   - Equipment: 11 power cages, 29 platforms, competition racks, monolift, kilo plates, dumbbells to 160 lb, strongman implements, sled run, boxing ring and MMA cage.
   - Pin: Esri PointAddress `32.6677555, -97.3290874` (score 100); OSM `way/498364604` is about 150 m away. About 5.2 mi from Montage Southside. Metroflex Gym Plano (already mapped) is a separate gym.
2. **Absolute Recomp Fort Worth** (`4931 Overton Ridge Blvd, Fort Worth 76132`):
   - Official site (`absoluterecompgyms.com/fort-worth-tx/`, Dec 20): open and staffed 24/7/365. Competition-grade racks, calibrated plates, exclusive machines, turf, cardio, posing room, locker rooms with private showers, men's and women's saunas.
   - Official join page: Single Club $65/mo, Multi-Club $70/mo, Pro Card $80/mo web rates before tax ($70.36 / $75.77 / $86.60 monthly with tax).
   - Pin: official page structured-data point `32.6751137, -97.40221`; Esri PointAddress about 5 m away. About 6.4 mi from Montage Southside. Other Absolute Recomp clubs already mapped.

### Reviewed and not added
- **HAR new rows (2 vs prior sweeps):** `17018 Planters Row` (Addison 75001, $2,450, 2BR 1,402 sf, Single Family) and `553 Valley View Dr` (Lewisville 75067, $2,450, 3BR 1,470 sf, Single Family) are single-family houses, not qualifying apartments or priority townhomes. The other 183 in-range rows had been seen in earlier sweeps.
- **Fort Worth apartments checked on official sites:** **Aviator West 7th** B2 (up to 1,129 sf) shows its one available unit on Feb 12, 2027, which misses the January 2027 move window. **The Bowery at Southside** (220 E Broadway Ave, 76104) qualifying 2BR units are not available until February 2027 (missing the January 2027 move window); **Firestone at West 7th** (1001 W 7th St, 76102) has attached garages and carports rather than a community parking garage. Neither was added.
- **Gyms:** **Panther City Strength** (6550 Camp Bowie Blvd Ste 121, Fort Worth) says on its official site that it is closed effective 12/21/26. Not added.
- **Supplement stores:** none added. **Nutrishop Fort Worth / Alliance** (3529 Heritage Trace Pkwy, Fort Worth) is a franchise chain with no store-level evidence of a strong OTC pre-workout selection; not added.

## 2026-12-19 (America/Chicago) — daily update

Daily pass one day after Dec 18 (main at 1a05f28). Rules unchanged: January 2027 move, 2+ BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory monthly fees and garage charges ($2,100 baseline; anything between is flagged), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged; Downtown Dallas, Bishop Arts, and White Rock Lake prioritized first), actual unit rows instead of "starting at" rents, pets allowed, Plano excluded. Dec 15 standing rule applied: apartment prices taken only from the property's own website or official availability page (never aggregators).

**Added: 0 housing, 1 gym (CLUB4 Fitness Coppell), 0 supplement stores.** Nothing removed or changed. L2 stays **56**. Gyms go from 105 to **106** (68 chain, 38 independent). Supplement stores stay **63**. `housing-photos.js` unchanged.

### Added (gyms)
1. **CLUB4 Fitness (Coppell)** (`820 S MacArthur Blvd Ste 130, Coppell 75019`, `chain: true`):
   - Official site (`club4fitness.com/locations/coppell/` and `/memberships/`, checked Dec 19, 2026): open; 24/7 access for Premium and Premium Plus members, with staffed/standard hours Mon–Thu 5:00 AM–11:00 PM, Fri 5:00 AM–9:00 PM, Sat 7:00 AM–8:00 PM, Sun 8:00 AM–8:00 PM.
   - Official 12-month ACH pricing: Basic $10/mo (staffed hours, fitness floor & cardio), Premium $25.99/mo (24/7 access, all clubs, studio/Les Mills/cycling classes, tanning/red light therapy, hydromassage), Premium Plus $35.99/mo (adds CLUB360 and Kids' Club).
   - Official amenities: spacious gym floor with fitness machines, CARDIO², functional turf area, saunas, red light therapy, locker rooms with showers, indoor cycling and specialty studios, Recover & Re-Caffeinate lounge.
   - Pin: Esri World Geocoder Subaddress `32.9513891, -96.9557549` (score 100). Not a new opening claim.

### Reviewed and not added
- **Housing (priority townhomes & apartments)**:
  - Priority townhomes checked (Bishop Arts / Oak Cliff, White Rock / Lakewood, Downtown / East Dallas): 629 N Tyler St ($2,750), 805 Melba St #B ($2,800), 422 W 9th St #103 ($3,800), 427 W 10th St #101 ($2,500), 727 W 10th St #108 ($3,150), 10023 Olmos Dr ($2,600), 4427 Viburnum ($3,200), 1504 Burlew St #101 ($3,700) — all over budget; 5088 Matilda St (1,038 sf, under 1,100 sf); 610 W 9th St (1920s-era duplex, 1 bath, no verified private garage).
  - Unmapped apartments checked directly on official sites: **The Drake White Rock** (7450 Coronado Ave — 0 units currently available on official floorplans), **The Armstrong at Knox** (4525 Cole Ave — 2BR B11 $4,638/mo), **Vidorra Knox District** (4700 McKinney Ave — studios start at $2,057/mo), **White Rock Views** (12-unit boutique 2BR/1BA community without a community parking garage).
- **Gyms & supplement stores**:
  - Previously reviewed/mapped gyms and stores deduplicated (Pinnacle Strength Grand Prairie, Progressive Overload Dallas Richardson, Bishop Arts Fitness, Cowboys Fit Downtown, Trophy Fitness Uptown, Alpha Fuel Nutrition, HercSupps, Fit Core Supplements, Ultimate Sports Nutrition, One Stop Nutrition Highland Village). M1 Labs is online-only; JSN Sports Nutrition promotes SARMs rather than verified legal OTC pre-workout focus. No new independent supplement store qualified.

## 2026-12-18 (America/Chicago) — daily update

Daily pass one day after Dec 17. `git pull --ff-only` showed main at 2768dd7 (the Dec 17 update), with no newer commits. Rules unchanged: January 2027 move, 2+ BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory monthly fees and garage charges ($2,100 baseline; anything between is flagged), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged; Downtown Dallas, Bishop Arts, and White Rock Lake prioritized first), actual unit rows instead of "starting at" rents, pets allowed, Plano excluded. Dec 15 standing rule applied: prices only from the property's own website or official availability page (for individually owned townhomes, the listing agent/MLS listing).

Sources: HAR rental results (first page per ZIP, newest first, through r.jina.ai) for all 22 ZIPs — priority townhome ZIPs first (75208, 75203, 75202, 75214, 75218, 75226), then 75201, 75204, 75206, 75207, 75219, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063, 75067 and 76051. 1,109 total rows parsed (173 in-range: 2+ BR, >=1,100 sf, $1,500–$2,450), diffed against Dec 17 and prior sweeps, index.html, and this changelog; saved in `dm-notes/1218/`. Also re-scanned unreviewed communities from `dm-notes/1128/bp_dallas.txt` in target Dallas ZIPs, plus targeted web searches for new lease-ups, priority-area townhomes, unmapped gyms, and unmapped independent supplement stores.

**Added: 1 housing (Parc at White Rock, L2), 4 gyms (Diesel Fitness, Club Studio Coppell, Club Studio Dallas — Lake Highlands, Club Studio Dallas — Arapaho Rd), 0 supplement stores.** Nothing removed or changed. L2 goes from 55 to **56**. Gyms go from 101 to **105** (67 chain, 38 independent). Supplement stores stay **63**. `housing-photos.js` updated with `L2|Parc at White Rock`.

### Added (housing, L2 orange layer)
1. **Parc at White Rock** (`7545 E Northwest Hwy, Dallas 75238`, White Rock Lake / Lake Highlands edge, adjacent to White Rock DART Station):
   - Official site (`parcwhiterock.com/floorplans/winecup-iii` and SecureCafe RentalOptions calculator, Dec 18, 2026): **Winecup III** 2/2, **1,237 sf**, **Apt #303** (3rd floor, available now).
   - Pricing: **$2,123/mo base** on a 12-month lease starting **Jan 4, 2027**, plus **$43/mo** required monthly fees from the official Fee Guide ($35 Valet Trash + $3 ConService Pest Control + $5 ConService Resident Billing Fee) = **$2,166/mo total** (**flagged**: between $2,100 baseline and $2,200 hard cap). On a **15-month lease**, #303 is **$2,031/mo base / $2,074/mo total**. Caveat noted transparently: 12-month base varies by move-in date ($2,220 / $2,263 total for Dec 18; $2,162 / $2,205 total for Jan 15), so a Jan 4 start or 15-month term is needed to stay at/under $2,200.
   - Parking: multi-story wrapped community parking garage verified on Esri World Imagery aerial and official Fee Guide (`$75 Per Garage Remote`; optional Reserved Parking Spot $100/mo — confirm unreserved garage parking is $0).
   - Quality & reviews: official gallery photos inspected (`parc_kitchen.jpg`, `parc_living.jpg`) — modern flat-panel wood-grain cabinetry, dark subway tile backsplash, light quartz-look counters, stainless appliances, wood-plank floors. Reviews: ApartmentRatings 4.2/5 (311 reviews), RentCafe 4.0, Chamber 3.3 (133 reviews), Yelp 2.7 (32 reviews); noted a 3-month-old HAR roach report so Trentin can ask on tour.
   - Pin: Esri PointAddress `32.8557563, -96.7322070` (score 100). Walk Score 47 (Car-Dependent), 1-min walk to White Rock DART Station (Blue Line) and White Rock Lake Park/trail.

### Added (gyms)
1. **Diesel Fitness** (`2901 Cityplace W Blvd #100, Dallas 75204`, `chain: false`, Local walk-in gyms):
   - Official site (`dieselfitness214.com`, © 2026): independent owner-operated gym in Uptown/Cityplace. Hours Mon–Fri 5:00 AM–10:00 PM, Sat–Sun 8:00 AM–6:00 PM. Out-of-town guest pass $40; monthly rates not posted. Multiple squat racks, 3 dumbbell racks, isolation machines, indoor turf, functional training area, boxing space, group classes, personal training, showers.
   - Pin: Esri PointAddress `32.8063272, -96.7959998` (score 100). Nearest mapped gym ~510 m away (LA Fitness).
2. **Club Studio (Coppell — Denton Tap Rd)** (`250 W State Highway 121, Coppell 75019`, `chain: true`):
   - Official site (`clubstudiofitness.com` clubid=1504, Fitness International LLC): open; Mon–Thu 5 AM–10 PM, Fri 5 AM–9 PM, Sat–Sun 7 AM–6 PM; $139/mo online single-member rate. Free weights, cardio strength floor, indoor pool, sauna, cryotherapy, red light therapy, recovery room, towels, personal training, boutique studios.
   - Pin: Esri PointAddress `32.9897000, -96.9997000` (score 100). No mapped gym within 500 m.
3. **Club Studio (Dallas — Lake Highlands)** (`7211 Skillman St, Dallas 75231`, `chain: true`):
   - Official site (`clubstudiofitness.com` clubid=1522): open; Mon–Thu 5 AM–10 PM, Fri 5 AM–9 PM, Sat–Sun 7 AM–6 PM. Free weights, cardio strength floor, functional training, indoor pool, sauna, cryotherapy, red light therapy, recovery room, towels, personal training, boutique studios. Shares address with older mapped LA Fitness pin (left untouched).
   - Pin: Esri PointAddress `32.8795599, -96.7362100` (score 100).
4. **Club Studio (Dallas — Arapaho Rd)** (`7007 Arapaho Rd, Dallas 75248`, `chain: true`):
   - Official site (`clubstudiofitness.com` clubid=1324): open; Mon–Thu 5 AM–10 PM, Fri 5 AM–9 PM, Sat–Sun 7 AM–6 PM; $169/mo online single-member rate. Free weights, cardio strength floor, functional training, sauna, cryotherapy, red light therapy, recovery room, pickleball, Beaming Cafe juice bar, towels, personal training, boutique studios.
   - Pin: Esri PointAddress `32.9632815, -96.7877891` (score 100). No mapped gym within 500 m.

### Checked and not added (housing)
- **HAR new/price-changed rows (6 vs Dec 17):**
  - `2719 Stonehaven Ct` (Irving 75038, $1,850, 3BR 1,150 sf, 1973 condo): **0 garages / 1 carport** — no private/attached garage.
  - `1249 W Hudgins St` (Grapevine 76051, $2,100, 3BR 1,482 sf, 1985 duplex): **Available February 15, 2027** — misses January 2027 move window.
  - `217 Cimarron Trl #5` (Irving 75063, $2,399 base, 3BR 1,437 sf, 1992 Valley Ranch condo): mandatory $245/mo amenities fee brings total to **$2,644/mo** (over cap), plus **no cats allowed**.
  - `4518 W Lake Highlands Dr` (The Colony 75056, $2,195 SFH), `619 Ava Trl` (Lewisville 75057, $2,400 SFH), `8945 Flicker Ln` (Dallas 75238, $2,299 1969 SFH): previously seen single-family houses, not qualifying apartments/priority townhomes.
- **Unreviewed apartments checked:**
  - **Tenison at White Rock** (7440 La Vista Dr, 75214): 2BRs max out at 1,026–1,046 sf (under 1,100 sf).
  - **5 Mockingbird** (5555 E Mockingbird Ln, 75206): B2 (#3216, 1,152 sf) starts at $2,108 base and B3 (1,171–1,176 sf) at $2,133 base; no itemized Fee Guide on floorplans page and online leasing pricing did not load, so total with mandatory fees could not be verified under $2,200.
  - **Priority townhome web checks:** 629 N Tyler St #108 (Bishop Arts, $2,750), 805 Melba St #B ($2,800), 427 W 10th St #101 ($2,500), 4315 Scurry St #203 ($3,400) all over townhome cap; 14400 Montfort Dr ($1,749, 1,083 sf) under 1,100 sf; 7546/7436 Brentcove Cir (75214, $2,195) have shared detached garage, not private/attached; 9215 Garland Rd #0221 (Reserve at White Rock) already handled.

### Checked and not added (gyms & supplement stores)
- **Gyms:** Power Play Fitness (17330 Preston Rd #120b, 75252 — semi-private personal training facility, no open-gym membership rates/terms verified); Progressive Overload Dallas (521 W Campbell Rd Ste 300, Richardson 75080 — outside target Dallas/suburb list); Silverback Fitt Gym (Kennedale — outside target areas); Crunch Fitness Lewisville (public filings / planned, not yet open); Oak Cliff guide (Planet Fitness 12th, Anytime Fitness Bishop Arts, Colaw Fitness, Fitness Connection Oak Cliff already mapped/checked; Oak Cliff Pilates, Jungle Studio, Darkside Muay Thai are class/fight studios; Inspire Fitness lacks verified open-gym details).
- **Supplement stores:** Alpha Fuel Nutrition (Lewisville), Fit Core Supplements (The Colony), and HercSupps (Plano/Richardson) already mapped; Ultimate Sport Nutrition, Nutrition Nation, and Nutritec already logged. BUFF Supplements (13727 Noel Rd, 75240) and VIP Supplement Warehouse (17390 Preston Rd Ste 360, 75252) lack official websites/verified OTC pre-workout inventory; One Stop Nutrition Highland Village (3196 Justin Rd #203, 75077) is a smoothie/juice bar without verified OTC pre-workout stock; Herbmart (6464 E Northwest Hwy) is an herbal/vitamin shop without verified pre-workout stock; M1 LABS is in Frisco (outside target areas).

## 2026-12-17 (America/Chicago) — daily update

Daily pass one day after Dec 16. `git pull` showed main at c85d115 (the Dec 16 update), with no newer commits. Rules unchanged: January 2027 move, 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline; anything between is flagged), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), actual unit rows instead of "starting at" rents, pets allowed, Plano excluded. Dec 15 standing rule applied: prices only from the property's own website or official availability page (for individually owned townhomes, the listing agent/MLS listing). Aggregators and brightplace were used only to find candidates and read resident-review scores.

Sources: HAR rental results (first page per ZIP, newest first, through the r.jina.ai reader) for 75201, 75202, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063, 75067 and 76051. The priority townhome ZIPs (75208, 75203, 75202, 75214, 75218, 75226) were fetched first. Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 (170 rows) were diffed against the saved Nov 25–Dec 16 sweeps, index.html and this changelog. Today's pages are saved in `dm-notes/1217/`. Also: the Nov 28 brightplace Dallas list was re-scanned for communities that were named but never reviewed (several were found and checked below), plus web searches for new lease-ups, priority-area townhomes, new gyms and new supplement stores.

**Added: 0 housing, 3 gyms (PARADIGM Gym Lakewood, PARADIGM Gym Highland Park/Lemmon Ave, MVEMENT), 0 supplement stores.** Nothing removed or changed. L2 stays **55**. Gyms go from 98 to **101** (64 chain, 37 independent). Supplement stores stay **63**. housing-photos.js unchanged.

### Added (gyms, "Local walk-in gyms" layer, chain:false)
1. **PARADIGM Gym (Lakewood)**: 5815 Live Oak St Unit 104, Dallas 75214 (Old East Dallas/Lakewood, near Live Oak and Skillman).
   - Official site (paradigmgyms.com memberships, day-pass, amenities and gallery pages, Dec 17): 24-hour member access through the app. Staffed hours are Mon–Fri 6 AM–8 PM and Sat–Sun 9 AM–5 PM. Platinum Pro is $169/mo month-to-month with no enrollment fee. Platinum Elite is $899 down plus $99/mo. Diamond Executive is $1,899/yr. A 1-day pass is $30, but it covers staffed hours only (no 24-hour access, scans or classes).
   - Equipment: official gallery photos show a full dumbbell rack, adjustable benches, power racks with barbells and plates, and plate-loaded machines. The gallery doesn't say which location each photo is from.
   - Recovery: infrared sauna, Normatec, Styku 3D scanner, SECA body-composition analyzer, towel service and private showers.
   - Pin: Esri PointAddress for 5815 Live Oak St, 32.812349, -96.7613741 (score 100). No mapped gym within 300 m.
   - Reason: an independent 24/7 gym with real free weights and racks, verified on its official site and not on any layer or in this log. The Dec 4, 2026 Perspire "Best Gyms in Dallas" guide, which surfaced it, was used only to find it.
2. **PARADIGM Gym (Highland Park / Lemmon Ave)**: 4140 Lemmon Ave Ste 250 & 275, Dallas 75219 (Oak Lawn).
   - The official memberships page says "NOW OPEN" for this address. Yelp also lists Paradigm at 4140 Lemmon Ave as a gym.
   - The membership join links on the page are for Lakewood, so Highland Park pricing and 24-hour access need confirming. The gallery doesn't label photos by location, so no club-specific equipment is claimed.
   - Pin: Esri PointAddress 32.8154806, -96.8094811 (score 100). Gloria's, a mapped restaurant, shares the street address.
   - Reason: a second operating location of the same verified independent gym, in an original map area. No opening date is claimed.
3. **MVEMENT (House of Health)**: 7560 Greenville Ave, Dallas 75231 (Greenville Ave between Ross and I-635). The address comes from the official site footer.
   - Official site (home, about, classes and membership pages, Dec 17): a 16,000 sq ft independent "social health club". Open gym has "top-of-the-line machines, free weights, and spacious workout areas".
   - Classes: LIFT Circuit (Strength and Sculpt), functional/HIIT, metcon with TRX and kettlebells, boxing, kickboxing and yoga.
   - Recovery and services: cold plunges, infrared saunas, Normatec, DEXA and 3D scans, childcare and a medical clinic.
   - It sells its own supplements in-house (whey, recovery and pre-workout), so it is mapped as a gym, not a supplement store. Membership prices appear only in images and Mindbody, so none are listed. Hours aren't on the fetched official pages, so none are listed.
   - Pin: Esri PointAddress 32.8850249, -96.7580385 (score 100).
   - Reason: an operating independent full gym with free weights and recovery, verified officially and not yet mapped or logged.

### Checked and not added (housing)
- **Trend Design District** (1531 Inspiration Dr, 75207; RPM Living; new to this log). This was the closest miss.
  - Official floor-plan and unit pages (trenddesigndistrict.com, Dec 17; totals include all mandatory fees): B2 2/2, 1,128 sf, **#2028 $1,944** (base $1,875) and **#4080 $1,969**, both available now. B6 1,327 sf: #3065 $2,054 (Feb 1) and #2064 $2,109 (Dec 23).
  - Those prices are only for **16–18-month leases**. The property's official cost-calculator data (RentCafe, linked from the site) prices #2028 at **$2,973 base / $3,042 total on a 12-month lease**.
  - For a January start, the same data shows #2028 at $1,946 base on a 16-month lease starting Jan 4 (about $2,015 total) and $1,990 base on an 18-month lease starting Jan 15. A 12-month lease is $3,068–$3,199 base.
  - Fees: mandatory $69/mo (amenity $30, doorstep trash $30, pest $6, trash admin $3). Reserved parking is $50/mo (optional).
  - Parking type: community parking garage. OSM way 674132481 (parking=multi-storey, private) sits on the parcel, and the Esri aerial shows a wrapped deck.
  - Pets: the official pet policy says all dog breeds and sizes are welcome ($400 fee, $25/mo, pet interview). Special: "4 weeks free" holiday banner.
  - Reviews: brightplace 4.2 overall, building quality 4.7.
  - **Not added:** the in-budget units (#2028, #4080, #3065, #2064) are not tagged "Upgraded". The official gallery shows two finish packages: an upgraded white package (in line with the reference listings) and a classic package with brown cabinets and granite (the same standard that kept Eleven10 and Arrive West End off). The "Upgraded" B6 units (#1014, #1016, #3021, #3067) are $2,276–$2,334 total, over the cap. The budget price also needs a 16–18-month lease (12-month is about $3,000+).
  - Worth re-checking if an Upgraded 2BR drops under $2,200 or the 12-month price falls.
- **AVANT on Market Center** (1955 Market Center Blvd, 75207; Sentinel; new to this log).
  - Official unit rows (avantmarketcenter.com, Dec 17): B2 1,171 sf #2129 at $1,891–$2,022, available **Jan 24, 2027**. B3 1,207 sf #2327 at $1,750–$1,911, available now. B7 1,306 sf #2400 at $2,042–$2,161, available Jan 8.
  - Official fees: pest control $3, usage-based water/sewer/trash plus 8%, and a $50/mo parking permit. Remote-access multi-level parking garage (official).
  - Pets: max 2, **35-lb limit** and breed restrictions.
  - **Not added on quality:** brightplace overall 2.5, building quality 2.8, management 2.8 (resident reviews cite frequent elevator and garage-door breakdowns, noise and mold), below the 3.4 overall that kept Alesio off. Walkability is graded F.
- **Not added on building quality:** Banyan Flats (building quality 1.7) and Maddox (building quality 2.5; B1 1,189 sf from $2,045).
- **Over the cap on official pages:**
  - Cortland Farmers Market: Pomegranate 1,115 sf from $2,227 including fees; Passionfruit is 1,058 sf.
  - Gables Villa Rosa: 2BR total from $2,823.
  - Glass House by Windsor: 2BR $3,093+.
  - The Monterey by Windsor: 2BR from $2,400.
  - Windsor Fitzhugh: 2BR from $2,667.
- **Over the cap per brightplace (official pages not needed):** Residences at the Grove (2BR $3,276+), One Dallas Center (2BR $2,826), Eastbridge (top of range $2,987; 2BR not under the cap) and Lofts at Mockingbird Station (1BR from $2,082). The Marquis of State Thomas's 2BR plan shows "contact for pricing" with no official price, so it wasn't added.
- **New HAR rows (3):**
  - **217 Lake Park Rd** (Lewisville 75057; MLS 21456163): a 1989 duplex townhome, 2/2.5, 1,588 sf, $1,800, attached 1-car garage, pets "Yes", $180 deposit.
  - Not added for now: it is a far-suburb, low-priority resale, and the HAR page loaded no listing photos, so finishes and condition can't be checked. Its twin, 215 Lake Park Rd, was listed in March at $2,100, but that is a different unit.
  - 11422 Lippitt Ave (75218; 1951 single-family, 3BR, 1,117 sf, $2,050, detached rear garage, pets case-by-case) is older house stock, not a townhome. 2200 N Mill St (Lewisville; 1970 4BR house, $2,400) was also passed over. Every other in-range row was already in an earlier sweep or this log.

### Gyms and supplement stores
- Gold's Gym North is already mapped. The Crunch Lewisville filings (Vista Ridge Plaza and 420 E Round Grove Rd) say construction runs Jan–Dec 2027, so they are not open. EōS Garland is out of area and only a filing.
- From the Perspire list: D-Town CrossFit, MADabolic and GRIT are class studios, and The Movement Standard is a mobility studio, so none was added. Trophy, Summit, Colaw and Hunger in the Wild are already mapped.
- Supplement searches returned stores already mapped or already reviewed (Alpha Fuel, Total Nutrition, Vitamin Shoppe, JSN). **Lean Kitchen** (Colleyville) is a meal-prep shop that also sells some supplements, not a supplement store. No new independent store was added.

### Notes
- Dedup: none of the three new gyms was on any layer or in this log, and no mapped gym is within 300 m of any of the three pins. The first 98 D.gyms objects and the rest of index.html are byte-identical to the Dec 16 version; the three objects were appended.
- Validation: the 3 inline scripts in index.html and housing-photos.js pass `node --check`. L2 55, gyms 101, supplement stores 63. Headless Chrome loads the page with D.gyms = 101 and no script errors.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-16 (America/Chicago) — daily update

Daily pass one day after Dec 15. `git pull` showed main at d6de6da (the Dec 15 update), with no newer commits. Rules unchanged: January 2027 move, 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), face rent on actual unit rows, pets allowed, Plano excluded. New standing rule from Dec 15 applied: prices only from the property's own website or official availability page, or for individually owned townhomes the listing agent/MLS listing itself. Aggregators were used only to discover candidates.

Sources: HAR rental results (first page per ZIP, through the web fetcher; direct requests, headless Chrome and headed Playwright all got a 403) for 75201, 75202, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063, 75067 and 76051. Priority townhome ZIPs (75208, 75203, 75202, 75214, 75218, 75226) were fetched first. Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 28–Dec 15 sweeps, index.html and this changelog (today's saved pages are in `dm-notes/1216/`). The Nov 28 BrightPlace Dallas list was re-checked for communities that were only named, never reviewed. Web searches covered new lease-ups, priority-area townhomes, new gyms and new supplement stores. Official property pages and Greystar fee data were used to verify the candidates.

**Added: 1 housing card (L2 Seville Uptown) and 1 gym (Recess Fitness Club, Mockingbird). No supplement store added.** Nothing removed or changed. L2 goes from 54 to **55**; gyms from 97 to **98** (64 chain, 34 independent); supplement stores stay **63**. housing-photos.js has one new key, `L2|Seville Uptown`.

### Added (housing)
1. **Seville Uptown** — 2626 Reagan St, Dallas 75219 (Oak Lawn / Uptown, just west of the Dallas North Tollway near the Katy Trail; built 2006, 3 buildings, 4 stories, 363 units; Greystar). It appeared only as a name in the Nov 28 `bp_dallas.txt` list and had never been reviewed or logged.
   - Official availability (sevilleuptown.com floor-plan pages, Dec 16, 12-month term): B1 Classic 2/2, 1,128 sf, **#0214 (floor 2) at $2,030 Total Monthly Leasing Price** (base $1,992), available Dec 22, 2026. B4 Classic 2/2, 1,202 sf: **#0137 (floor 1) at $2,115** and **#0225 (floor 2) at $2,145**, both available now.
   - Fees: the official total includes all mandatory monthly fees. Greystar fee data on the property's Greystar page lists Parking at $50/mo as an optional add-on, so with a garage space: about $2,080, $2,165 and $2,195. All are under the $2,200 cap, and #0214 is also under the $2,100 baseline.
   - Extra costs: pet rent $20/mo, usage-based water/sewer and electric, renters insurance. One-time: $75 application fee, $250 admin fee, $250 deposit.
   - Special: none shown on the official floor-plan pages. Aggregators advertise "up to 4 weeks free", which is not confirmed officially. Prices above are face rent.
   - January: **not confirmed.** #0214 shows Dec 22 and the other two show available now, so ask whether one can be held for a January start.
   - Not used: B1 Renovated 1,126 sf at $2,184–$2,204, B4 Renovated 1,202 sf at $2,360 and B2 Renovated 1,346 sf at $2,441. All are over the cap once the $50 parking is added, or on their own.
   - Parking type: community parking garage. The official FAQ mentions controlled access to a covered parking garage, the amenities list marks the garage "select units only", and the official gallery shows the gated garage entrance.
   - Pets: the official FAQ says the community is pet-friendly and "welcomes furry friends". Greystar fee data: $400 one-time pet fee, $20/mo pet rent, $28/yr pet registration. The official site says to contact leasing for current pet policies and restrictions, so breed rules need confirming. For Lucy (ESA), ask for an assistance-animal accommodation; approval is not assumed.
   - Quality: official finishes include quartz or granite counters, stainless appliances, wood-style floors, 10-foot ceilings, walk-in closets and private patios or balconies (select units). Official gallery photos show gray shaker cabinets, white counters, stainless appliances and wood-look floors, in line with the selected listings. The "Classic" units may have older finishes than the "Renovated" ones, so ask which package the listed units have.
   - Views: the amenities list says "stunning city views" for select homes. No view is claimed for the listed units (floors 1–2).
   - Reviews: RentCafe 4.5/5 from 39 reviews; Loc8NearMe 3.9 from 106 reviews.
   - Walkability: Walk Score 91 (walkscore.com, 2626 Reagan St). The Greystar page shows Transit 59 and Bike 65. Steps from the Katy Trail (official).
   - Distances (straight-line, no routed times): The Vitamin Shoppe (Lemmon Ave) about 0.6 mi; Equinox about 1.0 mi; Hunger in the Wild about 1.1 mi; LA Fitness (N Haskell Ave) about 1.4 mi. On-site 24/7 fitness center.
   - Pin: Esri PointAddress for 2626 Reagan St, 32.8071403, -96.813793 (score 100).
   - Photo: official gallery kitchen photo, labeled as not unit #0214, #0137 or #0225 and not identified as Classic or Renovated.
   - Sources: [official floor plans](https://sevilleuptown.com/floorplans/), [amenities](https://sevilleuptown.com/amenities/), [FAQ](https://sevilleuptown.com/faqs/), [gallery](https://sevilleuptown.com/gallery/), [Walk Score](https://www.walkscore.com/score/imt-seville-uptown-dallas).
   - Commute: ~14 min est. from 8.2 mi straight-line to Tower 909 (same 1.72 min per straight-line mile ratio). Not a live driving time.
   - Reason: an officially priced 1,128–1,202 sf 2BR in a covered-garage, pet-friendly Uptown community. It stays under the $2,200 cap with the $50 garage space added, and the finishes match the reference listings. January availability and the Classic finish package need a call.

### Added (gym)
1. **Recess Fitness Club (Mockingbird)** — 5706 E Mockingbird Ln Suite 310, Dallas 75206. Independent (chain:false), on the "Local walk-in gyms" layer. Not previously mapped or logged.
   - Official site (recessfitnessclub.com, locations and memberships pages, Dec 16): the Mockingbird club is "open now". Staffed hours are weekdays 5 AM–11 PM and weekends 7 AM–7 PM. Full-time membership is from $119/mo (annual) or $149/mo month-to-month. There is also a daytime plan from $89/mo, a $50 day pass and a $75 week pass.
   - The site shows a dumbbell run, a machine floor, barbells and plates, unlimited group classes, and recovery amenities (cold plunge, infrared sauna, compression boots). It is a boutique-style club, founded 2020, not a new opening.
   - Total Nutrition Mockingbird (mapped) is in the same building (Ste 180).
   - Pin: Esri PointAddress for 5706 E Mockingbird Ln, 32.8361468, -96.7696177 (score 100).
   - Note: the mapped "24 Hour Fitness" chain pin at the same suite (OSM node/4593898177) is the former tenant, which Yelp marks closed. It was left unchanged because this pass removes nothing.
   - Reason: an operating independent club with free weights, machines and recovery amenities, verified on its official site and not yet on the map.

### Checked and not added (housing)
- **610 W 9th St** (Bishop Arts 75208): 2/1 duplex, 1,100 sf, $1,900, off-street parking, no garage stated. Not a fit.
- **New HAR rows:** 2522 Adam Ln (Lewisville, 3BR townhome, $2,600), 8616 Augustine Rd (Irving, $2,900), 4718 Bryan St #501 ($3,266) and 4818 Manett St #104 ($3,250) (East Dallas townhomes), 413 N Patton Ave (Bishop Arts, 2026 house, $4,500), 431 Exposition Ave (Deep Ellum townhome, $3,000), 6525 Ravendale Ln and 6209/6211 Richmond Ave (Lakewood/White Rock, $3,195–$3,295), 611 Cobblestone Ln (Terraces of Las Colinas, $3,200) and 4211 Rawlins St #642 (3BR, $4,200) are all over the cap or ceiling. 5040 Pershing St and 5307 Morningside Ave are 1BR. 2808 Throckmorton St #209 (2BR, 960 sf, $1,215) is under 1,100 sf. 607 Cobblestone Ln ($2,600) was already logged on Dec 15.
- **Already mapped or logged:** 4703 Columbia Ave #104 ($2,200) and 9215 Garland Rd #0221 (Reserve at White Rock) are already handled. 1504 Barbara Dr (Lewisville townhome) still has pets unconfirmed as of Dec 15, and nothing today changed that. Every other in-range HAR row was already in an earlier sweep or this log.

### Gyms and supplement stores
- **Recess Fitness Club Uptown** (3102 Oak Lawn Ave): the official locations page says it is still pre-sale, "expected late February", so it was not added.
- **Empire Nutrition** (3001 Knox St): the website under that name belongs to a Long Island meal-prep business, so the Dallas store could not be verified. Not added.
- **4145 Belt Line Rd Ste 214, Addison:** CBD American Shaman, which doesn't count as a supplement store.
- Crystal Flower Health & Wellness (Grapevine) was already reviewed as an herbal store. Star Pilates, Club Pilates North, My Gym, Body Machine and Crunch Golden Triangle were already reviewed or are studios. West Davis Market is a grocery/café. No new supplement store was added.

### Notes
- Dedup: Seville Uptown and Recess Fitness Club (Mockingbird) were not on any layer before this pass. The existing entries in L2 and D.gyms are byte-identical to the Dec 15 version; the two new objects were appended.
- Validation: the 3 inline scripts in index.html and housing-photos.js pass `node --check`; L2 55, gyms 98, supplement stores 63; headless Chrome loads the page with both new entries in the DOM and no script errors.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-15 (America/Chicago) — daily update

Daily pass one day after Dec 14. `git pull` showed main at 55ad177 (the Dec 14 update), with no newer commits. Rules unchanged: 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), face rent on actual unit rows, pets allowed, Plano excluded.

Sources: HAR rental results (first page per ZIP, through the web fetcher; a direct request got a 403 again) for 75201, 75202, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063 and 75067 (76051 not fetched). Priority townhome ZIPs (75208, 75203, 75202, 75214, 75218, 75226) were fetched first. Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 28–Dec 14 sweeps, index.html and this changelog (today's saved pages are in `dm-notes/1215/`). Apartments.com could not be read this pass (the web fetcher timed out; a direct request got a 403). Listing-syndication pages (Coldwell Banker, Weichert, Realty Texas, RentHop) and official floor-plan pages were used to check candidates. Web searches covered new lease-ups, priority-area townhomes, new gyms and new supplement stores.

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **54**, gyms **97**, supplement stores **63**. housing-photos.js unchanged.

### Checked and not added (housing)
- **1504 Barbara Dr** (Park Lane Townhomes, Lewisville 75067; MLS 21454726, listed Dec 14; new to this log): 3/2.5 townhome, 1,478 sf, $2,100/mo, attached 1-car rear-entry garage, 1999 build, available Dec 15, 2026. Listing photos show a freshly painted, updated interior (LVP/laminate floors, dark-cabinet kitchen with stainless appliances, new bath vanities). It meets price, size and garage. But the MLS pet field reads only "Pets Allowed: Call" with "Restrictions: Animals", and RentHop notes no pets were specified. Because pets aren't confirmed, it wasn't added. It's also a far-suburban 1999 resale (low priority under the townhome focus). Worth re-checking if a later syndication confirms dogs are allowed.
- **Aura Main Street** (400 W Main St, Lewisville 75057; new to this log): official site and Rentable, Dec 15. 2BR plans B1.0 (1,003 sf, $2,316+ total) and B2.0 (1,066 sf, from $2,140 base / $2,261+ total) are under 1,100 sf. The 1,254 sf plan is $2,310–$2,525 and the 1,284 sf unit #5013 is $2,435. Over the cap.
- **Priority townhomes rechecked:** 701 N Lancaster Ave #105/#106 (2026 new build, 3/3.5, 1,941–1,965 sf, attached 2-car garage, skyline rooftop deck) and 512 N Lancaster St #10/#14 are $2,990–$3,150, over the ~$2,400 townhome ceiling. 2376 Longhorn St #C (White Rock area, $3,590) is also over. Reserve at White Rock (already on L2) official floor plans show B1 TH (2/2.5, 1,211 sf) from $1,905 and B2 TH (1,432 sf) from $2,140. It's already mapped, so no second pin.
- **HAR rows:** the diff found only three rows not seen before. 1504 Barbara Dr is covered above. 11503 Flamingo Ln (75218; 1951 single-family 3BR, 1,153 sf, $1,899) is older house stock with no garage shown. 11312 Lanewood Cir (75218; $2,600) and 309 Aveen Path (Lewisville; 4BR single-family, $2,435) are over the cap. 607 Cobblestone Ln (Terraces of Las Colinas, 2BR townhome, 1,825 sf, $2,600) is over the ceiling too. Every other in-range HAR row was already in an earlier sweep or this log, or it was an older house or fourplex, a 1BR, under 1,100 sf, or over the cap.

### Gyms and supplement stores
- New-gym results were out of area or already reviewed: the Crunch Golden Triangle opening (Fort Worth), Pilates Addiction East McKinney, Women of Strength (Keller), Star Pilates (already reviewed) and Club Pilates North (Collin County filing, already reviewed). None added.
- Supplement results were stores already mapped or already reviewed (5 Star Nutrition Dallas, HercSupps, Total Nutrition, GNC). Redefined Physique (Irving) is still only an Instagram "coming soon" post. Sculpt Fly Fitness & Nutrition is still only a sales-tax permit with a Mar 1, 2027 first sales date. **Herbal Solutions** (3224 S Westmoreland Rd, 75233; new to this log) is an herbal/natural-remedy store, with no evidence of a pre-workout or sports-supplement selection. CBD shops in the results are not supplement stores under his standard. No new store was added.

### Notes
- Dedup: none of the candidates above is on any layer, except Reserve at White Rock (L2), as noted.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-14 (America/Chicago) — daily update

Daily pass one day after Dec 13. `git pull` showed main at ef7dd96 (the Dec 13 update), with no newer commits. Rules unchanged: 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), face rent on actual unit rows, pets allowed, Plano excluded.

Sources: HAR rental results (first page per ZIP, through the web fetcher; a direct request got a 403 again) for 75201, 75202, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063, 75067 and 76051. Priority townhome ZIPs (75208, 75203, 75202, 75214, 75218, 75226) were fetched first. Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 28–Dec 13 sweeps, index.html and this changelog (today's saved pages are in `dm-notes/1214/`). Apartments.com could not be read this pass (the web fetcher timed out; a direct request got a 403), so Apartment List, Rentable, Zillow/Zumper/TurboTenant listing pages and official RentCafe floor-plan pages were used instead. Web searches covered new lease-ups (Dallas core and The Colony / Lewisville / Las Colinas), priority-area townhomes, new gyms and new supplement stores.

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **54**, gyms **97**, supplement stores **63**. housing-photos.js unchanged.

### Checked and not added (housing)
- **Jefferson Grandscape** (4050 Destination Dr, The Colony 75056; new 319-unit community with a parking garage; new to this log): official RentCafe floor plans, Dec 14, show total monthly prices that include all mandatory fees. B1 (2/2, 1,093 sf) is under 1,100 sf and has no price shown. The cheapest qualifying plan is **B2 (1,098–1,218 sf) at $2,344 total** ($2,218 base, 16-month term). B4 (1,442–1,505 sf) is $2,614 total. Rentable lists reserved parking at $65/mo on top. Over the cap.
- **Aura Crown Heights** (2100 E SH 121 Business, Lewisville 75056; Castle Hills / Crown Centre; Trinsic, opened Q4 2025, wrap parking garage; new to this log): official RentCafe floor plans, Dec 14. The cheapest 2BR is **B1.2, 1,139 sf, at $2,396–$2,516 total**. Other 2BR plans (1,151–1,285 sf) are $2,541–$2,861. The site says specials are available but doesn't give the amount. Over the cap on face price.
- **Stella Apartments Uptown** (2112 Boll St, 75204): only a name in the Nov 28 BP list until now. Apartment List (Dec 14) shows 2BR plans of 1,026 and 1,067 sf (under 1,100 sf) at $2,678 and $2,978 total. Not added.
- **The Juniper** (4003 Commerce St, Expo Park): a DFW Daily Brief piece from Dec 11 gives 2BR at $2,670–$3,530 base, plus $152.75/mo in mandatory fees. Already turned down as over the cap.
- **Gateway Oak Cliff** (400 S Beckley Ave, 75203; new to this log): 2BR B1 is 850 sf. Under 1,100 sf.
- **Priority townhomes rechecked:** 9215 Garland Rd #0221 (Reserve at White Rock, already on L2; a TurboTenant listing shows 2/2.5, 1,211 sf, private 2-car garage, $1,895, available Jan 23, 2027) is a unit in a community that's already mapped, so it wasn't added as a second pin (same handling as the earlier Rentler row). 629 N Tyler St #108 ($2,750) and 7416 Coronado Ave #18 ($2,895) are still over the ~$2,400 townhome ceiling. 10030 Garland Rd (Rentler, 2/2, 1,500 sf, $2,900) is also over the ceiling.
- **HAR rows:** the diff found only two rows not seen before. 714 E Wall St #105 (Grapevine 76051; 1981 condo, 2/2.5, 1,152 sf, $1,795) is in the same building as 714 E Wall St #111, which is already on the older Grapevine layer. The HAR row shows no garage, and it is 1980s condo stock like the 1970s–80s Irving condos turned down earlier. 4128 Pluto St "75212 CR 1" (filed under 75214) is a malformed 3BR row from an out-of-area brokerage, like the "5th Avenue 3960 Lo" and Coppell "CR 1" rows from the same agent. Neither added. Every other HAR row in range was already in an earlier sweep or this log (e.g. 222 N Rosemont Ave B, 830 N Zang #1303, 1100 N Zang #307, 4703 Columbia #104, 5519 East Side Ave, 6134 Llano Ave, 10030 Garland Rd #0203, 11329 Wyatt St, 224 Samuel Blvd #5, 9432 Penny Ln, 251 S Mill St #330, 701 E Main #22107, 4414 Westminster Dr, 4021 Winter Park Ln, the Las Brisas / Villas of Cottonwood Creek rows and the Lochwood / Casa Linda multifamily rows), or it was an older house or fourplex, a 3BR+, a 1BR, or over the cap.

### Gyms and supplement stores
- New-gym results were already mapped or already reviewed: Gold's Gym North (14060 Dallas Pkwy) is already on the gym layer. Crunch Fitness Lewisville (420 E Round Grove Rd) is still only planned. The Yard Gym (Addison), Star Pilates, My Gym White Rock, Hunger in the Wild and Dallas Barbell were already reviewed. Club Pilates North (18208 Preston Rd, a Collin County filing) is a class studio and outside the area. None added.
- Supplement results were stores already mapped or already reviewed (Total Nutrition, Alpha Fuel Nutrition, BeMoxie, LUXX, HercSupps, Nutrition Nation; the Camp Bowie store is still "opening soon" in Fort Worth). Redefined Physique (Irving) is still only an Instagram "coming soon" post. **Sculpt Fly Fitness & Nutrition** (Irving; new to this log) is only a Texas sales-tax permit filed Dec 9, 2026, with a first sales date of Mar 1, 2027. The aggregator classifies it as a restaurant and hides the address. There's no storefront or selection evidence. Not added.

### Notes
- Dedup: none of the candidates above is on any layer, except Reserve at White Rock (L2), 714 E Wall St (older Grapevine layer) and Gold's Gym North (gym layer), as noted.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-13 (America/Chicago) — daily update

Daily pass one day after Dec 12. `git pull` showed main at dd61e4a (the Dec 12 update), with no newer commits. Rules unchanged: 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), face rent on actual unit rows, pets allowed, Plano excluded.

Sources: HAR rental results (first page per ZIP, through the web fetcher; a direct request got a 403 again) for 75201, 75202, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063 and 75067 (76051 not fetched). Priority townhome ZIPs (75208, 75203, 75202, 75214, 75218, 75226) were fetched first. Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 28–Dec 12 sweeps, index.html and this changelog. Official sites and their SightMap unit feeds were used for The Gilman and Lumen; Apartment List and the official site for Copper Bishop Arts. Web searches covered new lease-ups, priority-area townhomes, new gyms and new supplement stores.

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **54**, gyms **97**, supplement stores **63**. housing-photos.js unchanged.

### Checked and not added (housing)
- **The Gilman** (4955 Fuller Ct, Irving 75038, Las Colinas; Rosewood/Barings, Kairoi; new 370-unit mid-rise, leasing since Sept 2026; new to this log): official SightMap feed, Dec 13. Cheapest 2BR is B1 1,118 sf #372 at **$3,372 base / $3,538 with the feed's $166 monthly fees** (available Jan 29). All 2BR rows (B1–B10, 1,110–1,393 sf) run $3,372–$4,260 base. Far over the cap. (The HAR row 4955 Fuller Ct #509 at $3,951 is the same building, B9 1,229 sf.)
- **Lumen** (515 Promenade Pkwy, Irving 75039, Las Colinas; new lease-up; new to this log): official SightMap feed, Dec 13. Cheapest 2BR is B3 Alt 1, 1,275 sf, #110 at **$2,539 base / $2,625 with $86 fees** on a 13-month term. Other 2BRs $2,571–$3,715 base. Over the cap.
- **Copper Bishop Arts** (505 W 8th St, 75208; new to this log): Apartment List (Dec 12) lists only studio/1BR rows (1BR up to 1,056 sf), with "up to 12 weeks free." The only 2BR plan on the official site is B1, 2/2, 1,240 sf; brightplace shows B1 #N1402 last listed at $3,079 (July 2026) and no 2BR available now. Official FAQ: garage and tuck-under spaces, fees may apply. Not added (no 2BR available, and the last 2BR price was over the cap).
- **Loma** (909 E Colorado Blvd, 75203): re-checked. The site still has no unit rows or prices (/floor-plans/ is a "page not found"). Still under-documented.
- **Bishop Modern** (217 Melba St, 75208; new to this log): 1BR / 1BR+study only (701–1,020 sf, from $2,069). No 2BR.
- **Cabana Design District** (899 N Stemmons Fwy, 75207): official page, 2BR from $2,963. Over the cap.
- **Deep Ellum Lofts**: official availability shows #F301 (D4, 1,172 sf, $1,868–$2,349, Jan 31) labeled a studio, not a 2BR.
- **Priority townhomes rechecked:** 7416 Coronado Ave #18 ($2,895), 805 Melba St B ($2,800) and 427 W 10th St #101 ($2,795, furnished) are still over the ~$2,400 townhome ceiling (already in this log). 6121 Oram St A (75214, 2005 end-unit townhome, 2/2.5, 1,228 sf, attached 2-car garage, $2,895; in the saved HAR 75214 sweeps above the price filter, first named here) is over the ceiling too. 10030 Garland Rd #2101 (75218, 2023, 2/2.5, 1,503 sf, $2,699; new HAR row) is over the ceiling too. 2201 Wolf St #4205 (75201, 1995, 2/2, 1,498 sf, $2,665) is under contract and over the ceiling.
- **New HAR rows:** 11329 Wyatt St (75218, 1958 duplex, 2/1, 1,200 sf, $1,800) and 10004 Olmos Dr (75218, 1958 duplex, 2/1, $1,650) are 1950s duplexes below the reference finish level. 1200 Main St #1413 (75202, 1974 condo, 2/2, 1,454 sf, $3,300) is over the cap. 4414 Westminster Dr, Irving 75038 (1973 condo, 2/1.5, 1,150 sf, $1,750) is a 1970s condo like 4402 Tophill Ln (turned down Dec 12). 555 Via Amalfi #210, Irving 75039 (2008, 2/2.5, 2,147 sf, $2,950) is over the ceiling. 4301 Keys Dr, The Colony (1984) and 1249 Marchant Pl, Lewisville (1999) are 3BR single-family houses. None added.
- Every other HAR row in range was already in an earlier sweep or this log (e.g. 222 N Rosemont Ave B, 1100 N Zang #307, 830 N Zang #1303, 4703 Columbia #104, 5519 East Side Ave, 6134 Llano Ave, 5917 E University #216, 224 Samuel Blvd #5, 9432 Penny Ln, 244 Turnberry Ln, 251 S Mill St #330, the Las Brisas / Villas of Cottonwood Creek rows and the Lochwood / Casa Linda multifamily rows), or it was an older house or fourplex, a 3BR+, a 1BR, or over the cap.

### Gyms and supplement stores
- **Body Mountain** (120 Express St, Dallas 75207, Design District; new to this log): the official site (bodymountain.com) confirms the address and hours (Mon–Fri 9AM–10PM regular, 5–9AM by appointment; Sat 9AM–2PM; Sun closed). It is built around personal training, group classes and online programs. Its Facebook page says "Open Gym", but the site gives no open-gym pricing or equipment list. Left off, the same standard used for training studios and for Legends Fit.
- **Redefined Physique** (1000 N Belt Line Rd #109, Irving): the official site and Fresha show an online coaching and massage business. The supplement store is still only an Instagram "coming soon" post. No storefront selection evidence. Not added.
- Other supplement results were stores already mapped or already reviewed (LUXX, Bemoxie, HercSupps, JSN, Nutrition Nation, the HQ Supps retailer list) or GNC/Vitamin Shoppe chain pages. No new independent store with a documented in-store pre-workout selection was found.

### Notes
- Dedup: none of the candidates above is on any layer.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-12 (America/Chicago) — daily update

Daily pass one day after Dec 11. `git pull` showed main at d3bad92 (the Dec 11 update), with no newer commits. Rules unchanged: 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), face rent on actual unit rows, pets allowed, Plano excluded.

Sources: HAR rental results (first page per ZIP, through the web fetcher; a direct request got a 403 again) for 75201, 75202, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75246, 75001, 75019, 75038, 75056, 75057, 75063 and 75067. 75039 timed out; 75238 and 76051 were not fetched. Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 28–Dec 11 sweeps, index.html and this changelog. Apartments.com was readable through the web fetcher this pass (used for Eleven10's fee table). Official pages and the official SightMap unit feed were used to check candidates. Web searches covered new Oak Cliff / Downtown lease-ups, new gyms and new supplement stores.

**Added: 1 gym (JOHN REED Fitness, Dallas / Preston Center, chain walk-in gym layer). No housing card and no supplement store added.** Nothing removed or changed. L2 stays **54**; gyms go from 96 to **97**; supplement stores stay **63**. housing-photos.js is unchanged.

### Added (gym)
1. **JOHN REED Fitness (Dallas / Preston Center)** — 8335 Westchester Dr Suite 40, Dallas 75225. Chain (gray "Chain walk-in gyms" layer).
   - Official club page (us.johnreed.fitness/clubs/dallas-tx, Dec 12): 30,000 sq ft club with free weights, racks ("Rack City"), machine and functional strength training, cardio, a cycling room and a group-fitness room. Hours Monday–Sunday 5AM–12AM. Membership prices are not on the club page, so none are listed.
   - Large chain club with live DJs and nightclub lighting, not a hardcore lifting gym. It was not on any layer or in this log. The nearest mapped gym/studio pin is about 1.8 km away (BE Fit Modern Pilates, a studio).
   - Not a new opening: a Feb 22, 2022 PR Newswire release announced the opening at this address.
   - Pin: OpenStreetMap/Nominatim match for 8335 Westchester Dr, 32.8645677, -96.8067804 (the Preston Center building OSM tags with Target and CVS at 8335). Suite 40's exact position inside the building is not mapped. Exa's place point (32.864497, -96.807469) is about 65 m west and was not used.

### Checked and not added (housing)
- **Eleven10 at Farmers Market** (1110 S Cesar Chavez Blvd, 75201; IRT Living; built 2015). Re-checked because the Dec 11 blocker (no official price, fee total or garage cost) is now resolved:
  - The official SightMap unit feed embedded on irtliving.com, Dec 12: 2F-1, 2/2, 1,311 sf. **#1003 (floor 1) $1,953, available now, but that price is for a 15–16-month lease.** The same feed's lease-term table prices #1003 at **$2,164 for 12 months** ($2,008 for 14, $2,085 for 13). #4003 (floor 4) $2,012, available Dec 28. #2003 $1,997, available Feb 13, 2027. 2C 1,174 sf #1074 $1,960. 2A rows are 1,090 sf (under 1,100).
  - January: the official online-leasing start-date list lets #1003 start through Jan 11, 2027 and #4003 start Jan 1–27, 2027. Prices and dates can change.
  - Fees (Apartments.com, community-provided, Dec 12): community fee $18, valet trash $30, pest control $5 and internet $65 = **$118/mo required**. "Garage Lot" parking fee $35/mo per vehicle. Dogs: $400 one-time fee, $30/mo, $0 deposit, breed restrictions (the official page shows the same $400 / $30). Admin fee $175, move-in fee $275, $75 application fee (the official banner currently advertises a $0 application fee and $100 to hold).
  - Math: #1003 = $1,953 + $118 + $35 garage = **$2,106 on the 15–16-month term** ($2,136 with Lucy). On a 12-month lease it is about $2,317, over the cap. #4003 ≈ $2,165 + pet.
  - **Not added on quality:** official gallery photos show espresso/dark-brown shaker cabinets with white counters and a glass-tile backsplash, a 2015-era finish package below Maple District Lofts / The Griffin / 4539 Cedar Springs. Dark cabinets are what kept Arrive West End off as a near-miss. Apartments.com renter rating is 3.6 (24 reviews). The only in-budget price also needs a 15–16-month lease. Best remaining Farmers Market fallback if quality rules relax.
- **Oakhouse** (900 E Colorado Blvd, 75203; new to this log): official floor-plan page (prices include all mandatory monthly fees). Market-rate 2BRs of 1,100 sf or more: only B6, 1,292 sf at **$2,429.35**, over the cap. Other priced 2BRs are 842–1,083 sf. The official amenities page lists a parking garage with 15 EV chargers and a sky lounge with downtown views. Some rows are P8 (income-restricted Essential Housing). Not added.
- **Loma** (909 E Colorado Blvd, 75203; 370-unit mixed-income mid-rise; new to this log): the official site says "now leasing", lists 2BR at 848–1,365 sf, a parking garage and a sky lounge with downtown views, but publishes no unit rows or prices (its /floorplans/ link returns 404). City permits were still being filed in Nov 2026. Under-documented. Re-check when unit pricing appears.
- **2504 State St #5, 75201** (new HAR row, $1,950): 1BR, 750 sf (Coldwell Banker / BHHS). Not 2BR.
- **New HAR rows:** 5917 E University Blvd #216, 75206 (1964 condo, 2/2, 1,118 sf, $2,050; 1960s condo with no garage stated). 224 Samuel Blvd #5, Coppell (1984 condo, 2/2.5, 1,329 sf, $2,200; over the baseline, and a 1980s suburban condo). 4402 Tophill Ln, Irving 75038 (1973, 2/2, 1,150 sf, $1,650; 1970s condo). 9432 Penny Ln, Irving 75063 (1986 single-family, 2/2, 1,446 sf, $2,295; over the cap, not a townhome). 301 Lily Ln, Lewisville 75057 (3BR). 1717 Glen Hollow Cir, Lewisville and 2406 Manchester Dr, Coppell (4–5BR houses). None added.
- Every other HAR row in range was already in an earlier sweep or this log (e.g. 222 N Rosemont Ave B, 1100 N Zang #307, 4703 Columbia #104, 10030 Garland Rd #0203, 5519 East Side Ave, 6134 Llano Ave, 5016 Bryan St #105, 244 Turnberry Ln, 1920 Argyle Ln, 130 Barrington Ln, the Las Brisas / Villas of Cottonwood Creek rows and the Lochwood / Casa Linda multifamily rows), or it was an older house or fourplex, a 3BR+, a 1BR, or over the cap.

### Gyms and supplement stores
- **Legends Fit Dallas** (2600 W Mockingbird Ln, 75235; new to this log): the official site confirms the address, 24/7 member access, staffed hours (Mon–Thu 11AM–7PM, Fri 6–11AM) and a $15 day pass. Its equipment copy is generic ("top-tier equipment") with no Dallas equipment list, and the classes and childcare are Rockwall-only. HQ Supps lists it as a retailer, but there is no store catalog. Left off, the same standard used for Oak Cliff Muscle Factory and Real Steel Gym.
- Supplement searches returned only stores already mapped or already reviewed (Alpha Fuel, Ultimate Sport Nutrition, Bemoxie, HercSupps, Total Nutrition, Luxx, Nutrition Nation, Nutrishop, Supplement Superstores). The HQ Supps retailer list adds IronBar Athletics (Grand Prairie), a gym listing, not a store. No new independent store with a documented in-store pre-workout selection was found.

### Notes
- Validation: all 3 inline scripts and housing-photos.js parse. L2 still has 54 entries. D.gyms is 97 (64 chain), with the first 96 unchanged. Supplement stores stay 63. Headless Chrome loads old and new pages with no script errors and the same 225 default-visible marker icons (the new pin is in the chain layer, which is off by default).
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-11 (America/Chicago) — daily update

Daily pass one day after Dec 10. `git pull` showed main at bac4c5c (the Dec 10 update), with no newer commits. Rules unchanged: 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), face rent on actual unit rows, pets allowed, Plano excluded.

Sources: HAR rental results (first page per ZIP, through the web fetcher) for 75201, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75001, 75019, 75039, 75056, 75063 and 75067. 75238 timed out; 75202, 75246, 75038, 75057 and 76051 were not re-fetched. A direct request to HAR got a 403. Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 25–Dec 10 sweeps, index.html and this changelog. Web searches covered new lease-ups and specials, Downtown / Deep Ellum building rent lists (rentbeagle, Dec 9), new gyms and new supplement stores. Official property pages and Greystar fee data were used to check candidates.

**Added: 1 housing card (L2 Amelia at Farmers Market). No gym or supplement store added.** Nothing removed or changed. L2 goes from 53 to **54**; gyms stay **96** and supplement stores **63**. housing-photos.js has one new key, `L2|Amelia at Farmers Market`.

### Added (housing)
1. **Amelia at Farmers Market** — 999 S Harwood St, Dallas 75201 (Farmers Market District / Downtown; built 2019, about 298 units, mid-rise; Greystar). New to this log and the map.
   - Official availability (ameliaatfarmersmarket.com B2 page, Dec 11): B2, 2/2, 1,139 sf, **#101 (floor 1) at $2,096.56 Total Monthly Leasing Price** (base $1,873), available now.
     - #120: $2,247.56, available now. Over the cap.
     - #350: $2,381.56, available Feb 7, 2027. Over the cap.
   - Fees: the official total includes all mandatory monthly fees. brightplace's copy of the Greystar fee table lists them as $223.56/mo: internet $75, **reserved garage parking $75**, vehicle registration $10, community amenity $25, doorstep trash $28, trash admin $3, pest control $5, stormwater admin $2.56. That matches the official total exactly, so the garage space is already inside the $2,096.56.
   - Extra costs: pet rent $25/mo (about $2,121.56 with Lucy) and metered utilities. One-time: $75 application fee, $200 admin fee, deposit from $150.
   - Special: none shown on the official floor-plan pages. Prices above are face rent.
   - January: **not confirmed.** #101 shows as available now, so ask whether it can be held for a January start.
   - Not used: B1 1,044 sf (under 1,100 sf) and B3 1,173 sf at $2,225.56 (over the cap).
   - Parking type: community parking garage. The official FAQ describes a "gated multi-level attached parking garage" where all spaces are reserved at an added monthly cost. The aerial was not used to confirm it.
   - Pets: official policy is pet-friendly, $500 one-time fee, $25/mo per pet, $20–$30/yr screening fee. Breed restrictions apply; ask the leasing team.
   - Quality: official finishes include quartz counters, three cabinet schemes, side-by-side refrigerators, soft-close cabinets, tile backsplash, walk-in showers, built-in closets, NEST thermostats and in-unit W/D. Amenities include a 5th-floor rooftop infinity pool and sky lounge with downtown views, a second courtyard pool, coworking and a golf simulator. Official gallery photos (real photography) show white flat-panel cabinets, subway tile, stainless appliances and wood-look floors, in line with the selected listings.
   - Views: an official gallery photo shows a skyline view from an upper-floor unit. #101 is on the 1st floor, so no view is claimed for it.
   - Reviews: brightplace 4.2/5 from 200+ reviews (maintenance 4.2, management 4.2, building quality 2.9). Complaints cover hallway and elevator cleanliness, pet waste, some roach reports, garage-gate and entry security, and fees, with some saying service slipped after Greystar took over in fall 2025. These are flagged on the card. The overall rating is well above the 3.4 that got Alesio turned down.
   - Walkability: Walk Score 93, Transit 77, Bike 72 (walkscore.com). Directly across from the Dallas Farmers Market (official FAQ).
   - Distances (straight-line, no routed times): The Griffin about 0.9 mi; Planet Fitness Columbia Ave and LA Fitness N Haskell about 2.0 mi each; Hunger in the Wild about 2.6 mi; Luxx Sports Nutrition about 3.3 mi. On-site 24-hour fitness center; drive to an outside serious gym.
   - Pin: Esri PointAddress for 999 S Harwood St, 32.7770468, -96.791114 (score 100). The Nominatim hit (32.7771517, -96.7905698) is a point on the S Harwood St road way about 55 m east, so it was not used.
   - Photo: official gallery kitchen photo ("unit kitchen"), labeled as not unit #101. The official B2 kitchen image is a rendering, so it was not used.
   - Sources: [official B2 plan](https://ameliaatfarmersmarket.com/floorplans/b2/), [floor plans](https://ameliaatfarmersmarket.com/floorplans/), [amenities](https://ameliaatfarmersmarket.com/amenities/), [FAQ (parking)](https://ameliaatfarmersmarket.com/faqs/), [gallery](https://ameliaatfarmersmarket.com/gallery/), [brightplace fee table/reviews](https://www.brightplace.ai/property/tx/dallas/amelia-farmers-market/units/392ea015-b269-4f8f-8a78-93ca1484f60d), [Walk Score](https://www.walkscore.com/score/amelia-at-farmers-market-dallas).
   - Commute: ~18 min est. from 10.5 mi straight-line to Tower 909 (same 1.72 min per straight-line mile ratio). Not a live driving time.
   - Reason: a 2019 Downtown garage community. An officially priced 1,139 sf 2BR comes in under the $2,100 baseline all-in, including mandatory fees and the reserved garage space, and the finishes match the reference listings. January availability and the review concerns need a call.

### Checked and not added (housing)
- **Eleven10 at Farmers Market** (1110 S Cesar Chavez Blvd, 75201; IRT Living; new to this log). Third-party rows put a 2/2 1,311 sf unit at about $1,945–$2,065: #1003 available now; #4003 available Dec 28 at $2,004 (Rentable), $2,057 (Rentable snippet) or $2,065 (predict.rent). 2/2 1,165 sf #4076 is about $1,933, available now; the January row #4002 is 1,090 sf. The official IRT page lists garage parking available, a 1 Gig Wi-Fi package, and pets at $400 plus $30/mo. It doesn't show prices, the mandatory fee total or the garage cost, and third-party parking figures conflict ($0 community garage vs $50 assigned). The rows aren't documented well enough against the cap. Not added this pass; worth re-checking if official pricing can be read.
- **Amelia** B1/B3 rows: see above (under 1,100 sf or over the cap).
- **Modera St. Paul**: 2BR of 1,100 sf or more is still from $2,490 (#303, dallashighriseapartments.com, Dec 9). Over the cap. **Indie Deep Ellum**: Zillow shows 2BR from $2,010+ with up to 1.5 months off through Dec 15. The 1,109 sf B3 was already shown over the cap with garage (Dec log). Not added.
- **HAR, new rows:** 244 Turnberry Ln, Lewisville 75067 (2005 townhome, **3BR**, 1,850 sf, $2,295; a far-suburban townhome with no detail page or garage/pet facts read). 5519 East Side Ave, 75214 (1985 multifamily, 2/2, 1,848 sf, $2,250; over the cap, no garage stated). 3788 Vitruvian Way K1, Addison (1971 townhome, 3BR, $2,500; over the ~$2,400 ceiling). None added.
- Every other HAR row in range was already in an earlier sweep or this log (for example 1100 N Zang #307, 4703 Columbia #104, 10030 Garland Rd #0203, 6042 Vickery, 5016 Bryan St #105, 222 N Rosemont Ave B, 6134 Llano Ave, 4405 Jenkins St, 4021 Winter Park Ln, 1920 Argyle Ln, 802 Milton Way and the Lochwood / Casa Linda multifamily rows), or it was a 1900s–1980s house or fourplex, a 3BR+, or over the cap.

### Gyms and supplement stores
- New-gym searches returned only items already reviewed or out of the area. Crunch Fitness Lewisville (Vista Ridge Plaza) is still a filing, with construction January–November/December 2027. The Yard Gym (Addison; TDLR completion date Dec 22, 2026, no opening confirmed) was already turned down. Crunch Golden Triangle is in Fort Worth. **Be Fit Modern Pilates** (6761 N MacArthur Blvd #140, Irving; TDLR inspection complete) is a class studio, not an open gym. None added.
- **Real Steel Gym** (4570 Brass Way, Redbird / far south-west Dallas) came back up. A search snippet of its homestead page describes 3,500 sf of free weights, 24/7 member access and $40/mo, and a do214 piece (Oct 22, 2026) lists it. The official page could not be read in full (a direct request was blocked, and the web fetcher returned only the title and phone), and it gives zip 75233 in one place and 75236 in another. It is also well outside the mapped areas. Left off as on the earlier pass.
- Supplement searches returned only stores already mapped or already reviewed (Alpha Fuel Nutrition, BeMoxie Dallas, HercSupps, Nutrition Nation, Fitness Store by Bella & Co.). HercSupps of Melissa and the Nutrition Nation Camp Bowie store are outside the area. No new independent store was found.

### Notes
- Dedup: Amelia at Farmers Market and Eleven10 appeared only as names in the Nov 28 BP list (`bp_dallas.txt`) and were never reviewed or mapped. Nothing else above is on any layer.
- Validation: all 3 inline scripts and housing-photos.js parse. L2 has 54 entries, and the first 53 are byte-identical to the previous version. Gyms (96) and supplement stores (63) are unchanged. Headless Chrome loads the page with no script errors and draws 230 marker icons (229 before).
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-10 (America/Chicago) — daily update

Daily pass one day after Dec 9. `git pull` showed main at 7f5cb5e (the Dec 9 update), with no newer commits. Rules unchanged: 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), face rent on actual unit rows, pets allowed, Plano excluded.

Sources: HAR rental results (first page per ZIP, through the web fetcher) for 75201, 75202, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063 and 75067 (76051 was not re-fetched). Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 28–Dec 9 sweeps, index.html and this changelog. Apartments.com could not be read this pass (the web fetcher timed out; a direct request got a 403), so Apartment List, Zillow and official/manager pages were used instead. Web searches covered new lease-ups and specials, townhomes with attached garages in the priority areas (Downtown, Bishop Arts / Oak Cliff, White Rock), new gyms and new supplement stores.

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **53**, gyms **96**, supplement stores **63**. housing-photos.js unchanged.

### Checked and not added (housing)
- **Abstract at Design District** (1931 Market Center Blvd, 75207; new to this log): Apartment List (verified Dec 10) shows total prices for B3 Alt1, 2/2, 1,284 sf, at $2,223 (#1401, Feb 18), $2,251 (#1201, Dec 25) and $2,318 (#1301, now), and B3, 1,257 sf, at $2,265 (#3306, Jan 9). Every 2BR row of 1,100 sf or more is over the $2,200 cap. The B2/B2E rows ($2,101–$2,108) are 1,075–1,077 sf, under 1,100 sf. Pets are allowed and "Garage" is listed, but the garage type wasn't confirmed. Special: $500 for move-in by Dec 19. Not added.
- **1400HiLine** (1400 Hi Line Dr, 75207, Design District high-rise, built 2012; new to this log): Zillow shows a gated parking garage, skyline views and pets allowed, but the 2BR rows are B5 1,436 sf at $3,326 (#815) / $3,516 (#1815) and B11 1,563 sf at $4,415 base, with up to 10 weeks free on 2BR. Over the cap on face rent. Not added.
- **MAA Addison Circle** (5009 Addison Circle): already on the map (Addison group), so no second pin. For reference, the MAA site today shows 2/2 rows at 1,148 sf from $2,020 and #3600 (1,222 sf, 3rd floor) from $2,070, both available Dec 10, plus a required $18/mo community fee; the multi-level parking garage is listed, and a garage rental is optional from $50/mo. The existing card was not edited.
- **Benton** (19002 Dallas Pkwy, 75287; new to this log): B3 1,209 sf from $1,830, pets OK, but Apartment List says it "does not offer parking" (no community garage), and it is outside the mapped areas. Not added.
- **Vance at Bishop Union** (111 W Davis St): Rentable shows 2/2 1,153 sf from $2,396+ face (#2413, #2227, #2615), 4 weeks free by Dec 31. Over the cap on face rent, the same result as before. **Modera St. Paul**: Apartment List now shows 2BR rows of 1,100 sf or more from $2,690 (B06 #303). Over the cap. Not added.
- **Townhomes in the priority areas:** 805 Melba St B (75208, Bishop Arts; 2015 half duplex, 2/2.5, 1,665 sf, private garage, pets yes, $2,800; new to this log) and 629 N Tyler St #108 ($2,750; already in this log) are over the ~$2,400 townhome ceiling. 7416 Coronado Ave #18 is still $2,895 (already in this log). A locator listing called "White Rock Townhomes" (attached garages, near the Arboretum) doesn't name the property; its description matches Reserve at White Rock, which is already on L2. Not added.
- **HAR:** the only row in range not seen before was 6134 Llano Ave (75214, 1937 multifamily, 2/2, 1,510 sf, $1,850). It is not apartment-community or townhome stock and has no garage. Not added. Every other HAR row in range was already in an earlier sweep or this log (for example 1100 N Zang #307, 830 N Zang #1303, 2175 Tucker #2102, 10030 Garland Rd #0203, 4703 Columbia #104, 432 Josephine St, 6042 Vickery, 3314 Douglas #205, 251 S Mill St #330, 701 E Main #22107, 408 Santa Fe Trl #61, 2464 Southcourt Cir and the Las Brisas Hills / Villas of Cottonwood Creek rows), or it was a 1900s–1980s house or fourplex, a 3BR+, or over the cap.

### Gyms and supplement stores
- New-gym searches found only openings already reviewed or out of the area: Crunch Golden Triangle (Fort Worth), Women of Strength (Keller), My Gym White Rock (children's gym, Jan 12, 2027), Davis Gym / True Results (Keller; TDLR renovation filing, finish date June 2027) and Élan Sculpt Club (Frisco; a class studio with a planned Dec 25 opening). **Crunch Fitness Lewisville** (420 E Round Grove Rd, Vista Ridge Plaza) is still a plan; a Dec 6 report gives construction as January–December 2027. None added.
- Supplement searches returned only stores already mapped or already reviewed (Bemoxie, HercSupps, Redefined Physique, which still has only an Instagram "coming soon" post). **Castle Nutrition** (Hickory Creek; new to this log) has only a Texas sales-tax permit record (first sales date Dec 1, 2026). The record "does not record an opening day or a storefront," it gives no street address without a paywall, and the store is outside the area. No new store was added.

### Notes
- Dedup: none of the new candidates above is on any layer. MAA Addison Circle is already mapped.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-09 (America/Chicago) — daily update

Daily pass one day after Dec 8. `git pull` showed main at 1333dd7 (the Dec 8 update), with no newer commits. Rules unchanged: 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), face rent on actual unit rows, pets allowed, Plano excluded.

Sources: HAR rental results (first page per ZIP, through the web fetcher) for 75201, 75202, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75238, 75246, 75001, 75019, 75039, 75056, 75063 and 75067 (75038, 75057 and 76051 were not re-fetched). Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 28–Dec 8 sweeps, index.html and this changelog. Web searches covered new lease-ups and specials, townhomes with attached garages in the priority areas, new gyms and new supplement stores.

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **53**, gyms **96**, supplement stores **63**. housing-photos.js unchanged.

### Checked and not added (housing)
- **SaddleBrook Apartments** (5353 Keller Springs Rd, 75248, Far North Dallas by Addison; new to this log): the official floor-plan pages show B2, 2/2, 1,118 sf, at $1,846 for #2424 (Nov 23), #0521 (Dec 29) and #1621 (Jan 8, 2027), and B4, 1,154 sf, at $2,058. Pets are allowed. Every home has a private attached garage, but it is a gated garden-style community with no community parking garage. The finishes (W/D connections, garden tubs, "DSL available") are below the four reference listings. Not added.
- **3230 Elihu St** (75210, Fair Park; new to this log): a 3-story townhome, 2BR / 3.5 bath, 1,456 sf, attached garage, pets OK, $2,250 (Homefinder only, "available today" since Nov 15). It is outside the mapped areas. It has only one source, a truncated description, no year built and no January date, so it is poorly documented. Not added.
- **Modera St. Paul** (400 S St Paul St): the 2BR rows of 1,100 sf or more start at #516, 1,154 sf, $2,365 (dallashighriseapartments.com, checked Dec 7), plus $50–$200 for the garage. That is over the cap on face rent, the same result as before. Not added.
- **Over the townhome ceiling:** 7416 Coronado Ave #18 (75214, 2005, 2BR 1,930 sf, attached 2-car garage, $2,895 on Zillow); 4415 Gennaro St (75204, 2/2.5, attached 2-car garage, $2,850); 2348 Rook Dr (75211, $2,900, already in this log). **Outside scope:** 2925 Spruce Valley Ln #304 (75233, 2026 townhome, $1,900). **Over the cap:** 1801 N Pearl St #2106 (75201, 2BR 1,149 sf, $3,367).
- **New HAR rows below standard:** 222 N Rosemont Ave B (75208, 1949 multifamily, 1 bath, $2,000); 4405 Jenkins St (The Colony, 1983 house, 1 bath, $1,850). Not added.
- Every other HAR row in range was already in an earlier sweep or this log (for example 1100 N Zang #307, 10030 Garland Rd #0203, 4703 Columbia #104, 432 Josephine St, 6042 Vickery, 4021 Winter Park Ln, 408 Santa Fe Trl #61, 525 Ranch Trl #146 and the Lochwood / Casa Linda multifamily rows), or it was a 1900s–1980s house or fourplex, a 3BR+, or over the cap.

### Gyms and supplement stores
- New-gym searches found **Crunch Fitness Lewisville** (former Painted Tree / Bed Bath & Beyond box at Vista Ridge Plaza). Reports from Dec 6–8 describe it as planned, not open. Not added. **The Yard Gym** (Addison) was already turned down. Crunch Golden Triangle (Fort Worth), Women of Strength (Keller), Star Pilates, Body Machine Fitness Uptown and My Gym White Rock were already reviewed. None added.
- Supplement searches returned only stores already mapped or already reviewed (LUXX, Bemoxie, Ultimate Sport Nutrition, 5 Star, JSN, Nutrition Nation, HercSupps), plus chains and MAN Sports (a brand/lab listing, not a store). Redefined Physique (Irving) still has only an Instagram "coming soon" post. The Colony's new-permit list for the week of Dec 7 has no supplement retailer. No new store was added.

### Notes
- Dedup: none of the candidates above is on any layer.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-08 (America/Chicago) — daily update

Daily pass one day after Dec 7. `git pull` showed main at 71fb047 (the Dec 7 wording fix), with no newer commits. Rules unchanged: 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), face rent on actual unit rows, pets allowed, Plano excluded.

Sources: HAR rental results (first page per ZIP, through the web fetcher) for 75201, 75202, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75238, 75246, 75001, 75019, 75038, 75039, 75056, 75057, 75063 and 75067 (76051 was not re-fetched). Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 28–Dec 7 sweeps, index.html and this changelog. Web searches covered new lease-ups and specials, new gyms and new supplement stores.

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **53**, gyms **96**, supplement stores **63**. housing-photos.js unchanged.

### Checked and not added (housing)
- **South Side Flats** (1210 Botham Jean Blvd, 75215, The Cedars; new to this log): Apartment List (verified Dec 8) shows B3, 2/2, 1,132 sf: #1151 at $1,799 and #1496 at $1,804 total, both available now on 9-month terms. The only January row is #1231, a 912 sf B1. Pets are allowed. Apartment List's FAQ says the community "does not offer parking", so the community-garage rule isn't met. January availability for a 1,100 sf+ unit is also unconfirmed. Not added.
- **The Arbors of Las Colinas** (1000 San Jacinto Dr, Irving; new to this log): Rentable shows a 1,139 sf 2/2 from $1,549+ (available now, Dec 9, Feb 4, Mar 7) with 6 weeks free by Dec 15. It is a 408-unit garden community with $25/month reserved surface parking and a $45/month washer-dryer rental. There is no community garage, and finishes are below the four reference listings. Not added.
- **The Banks at Las Colinas** (900 Lake Carolyn Pkwy): aptlocator shows 2BR at 1,117 sf or more from $2,652 (#465), with 1,268–1,307 sf from $2,990, plus 6 weeks free. Over the cap on face rent. Already reviewed in this log. **Modera Trailhead** (7532 E Grand Ave): B01 1,122 sf from $2,850 with up to 8 weeks free. Over the cap on face rent. Not added.
- **New HAR rows over the cap or below standard:** 4955 Fuller Ct #509 (Irving 75038, 2026, 2BR 1,229 sf, $3,951); 4739 Gretna St #101/#104 (75207, 2026 townhomes, 2BR 1,943 sf, $3,995/$3,950); 5837 Oram St #5 (75206, 2025 townhome, $4,195); 2201 Wolf St #4205 (75201, 1995, $2,665); 10723 Lake Gardens Dr (75218, 1963 multifamily, 1 bath). None added.
- Every other HAR row in range was already in an earlier sweep or this log (for example 1100 N Zang #307, 381 E Greenbriar #1003, 10030 Garland Rd #0203, 4703 Columbia #104, 432 Josephine St, 5016 Bryan St #105, 6042 Vickery, 251 S Mill St #330, 701 E Main #22107, 270 Legends Dr, 802 Milton Way, 408 Santa Fe Trl #61, 525 Ranch Trl #146 and the Las Brisas Hills / Villas of Cottonwood Creek rows), or it was a 1900s–1980s house/fourplex, a 3BR+, or over the cap.

### Gyms and supplement stores
- New-gym searches found only out-of-area openings: Absolute Recomp Arlington (Nov 21), Crunch Golden Triangle (Fort Worth) and Women of Strength (Keller). The in-area Absolute Recomp clubs (Las Colinas and Lewisville) are already on the map. OAKFIT (Addison) was already turned down. None added.
- **Project LeanNation Coppell** (230 N Denton Tap Rd #150) is a meal-prep and coaching store that also sells some supplements, not a pre-workout specialty store. **Fitness Store by Bella & Co.** (Frisco) is outside the area and was already reviewed. BeMoxie Dallas and HercSupps Richardson are already mapped. No new store was added.

### Notes
- Dedup: none of the candidates above is on any layer.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-07 (America/Chicago) — daily update

Daily pass one day after Dec 6. `git pull` showed main at d14abee (the Dec 6 update), with no newer commits. Rules unchanged: 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes (up to about $2,400, flagged), face rent on actual unit rows, pets allowed, Plano excluded.

Sources: HAR rental results (first page per ZIP, through the web fetcher) for 75201, 75202, 75203, 75204, 75206, 75208, 75214, 75218, 75219, 75226, 75246, 75056, 75057, 75067, 75001, 75019, 75039 and 75063 (75207 timed out; 75038, 75238 and 76051 were not re-fetched). Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 28–Dec 6 sweeps, index.html and this changelog. Web searches covered new lease-ups, new gyms and new supplement stores.

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **53**, gyms **96**, supplement stores **63**. housing-photos.js unchanged.

### Checked and not added (housing)
- **5016 Bryan St #105** (75206, Bryan Heights; new to this log): 2018 townhome, 2/2.5, 2,103 sf, 3 stories, $2,600 on HAR. Over the ~$2,400 townhome ceiling. Not added.
- **Dakota at Bishop Arts** (Apartment List, Dec 4): Dylan 1,127 sf from $1,939 and Presley 1,214 sf #1202 $2,199 (Dec 20). Already turned down (detached private garages, not a community parking garage). No change.
- **Indie Deep Ellum** and **The Willow** (Deep Ellum) were already reviewed; the snippet of The Willow's page I read showed priced studio and 1BR rows only (2BR not priced this pass). **UNITi Bishop Arts** is student-style 3x3 / studio stock. Not added.
- Every other HAR row in range was already in an earlier sweep or this log (for example 1100 N Zang #307, 381 E Greenbriar #1003, 10030 Garland Rd #0203, 4703 Columbia #104, 5618 Lindell #7, 432 Josephine St, 270 Legends Dr, 701 E Main #22107, 408 Santa Fe Trl #61, 525 Ranch Trl #146, 802 Milton Way), or it was a 1900s–1980s house/fourplex, a 3BR+, or over the cap.

### Gyms and supplement stores
- **Star Pilates** (642 Uptown Blvd; launch party Dec 13) is a class studio, the category already turned down. **Sandy Lake CrossFit** (Coppell) is a coached CrossFit box, consistent with earlier CrossFit rejections. BMF Uptown and My Gym White Rock were already reviewed. None added.
- **Precision Sports Nutrition** (directory listings at 1565 W Main St, Lewisville) now lists its store at 2104 Sadau Ct #106, Denton 76210, outside scope; the Lewisville building's mapped store is Alpha Fuel Nutrition. **Nutrition Ranch** (5805 Saintsbury Dr, The Colony) is a Herbalife shake club, not a pre-workout store. **OrganyLife** (6805 Main St #430, The Colony) has only a directory listing with a toll-free number and no verifiable storefront selection. No new store was added.

### Notes
- Dedup: none of the candidates above is on any layer.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-06 (America/Chicago) — daily update

Daily pass one day after Dec 5. `git pull` showed main at 881d639 (the Dec 5 update), with no newer commits. Rules unchanged: 2BR, at least 1,100 sf, $2,200 hard cap for apartments including mandatory fees and garage charges ($2,100 baseline), community parking garage for apartments, private/attached garage for townhomes, face rent on actual unit rows, Plano excluded.

Sources: HAR rental results (first page per ZIP, through the web fetcher; direct box requests were 403 on earlier days) for 75201, 75202, 75203, 75204, 75206, 75207, 75208, 75214, 75218, 75219, 75226, 75238, 75246, 75056, 75057, 75067, 75001, 75019, 75038, 75039, 75063 and 76051. Rows with 2+ beds, at least 1,100 sf and $1,500–$2,450 were diffed against the saved Nov 25–Dec 4 sweeps, index.html and this changelog. Web searches covered new lease-ups, new gyms and new supplement stores.

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **53**, gyms **96**, supplement stores **63**. housing-photos.js unchanged.

### Checked and not added (housing)
- **EastEnder** (1506 N Prairie Ave, 75204; built 2026; new to this log): the only 2BR is B1, 2/2, 1,169 sf. Apartment List (verified Dec 1) shows total prices of $2,671 (#206), $2,721 (#306) and $2,881 (#406) on 15-month terms, all available now. An NTREIS listing for #206 mentions 8 weeks free on a 15-month lease. Parking is listed as "Carport, Covered, Detached, Garage, Parking Lot". Over the $2,200 cap on face rent. Not added.
- **6042 Vickery Blvd, 75206** (HAR; 1935 multifamily, 2BR 1,326 sf, $2,350): over the apartment cap, and it is not townhome stock with an attached garage. Not added.
- **East Village II** (4315 Scurry St #105, 75204; 2026 townhome, 2/2.5, 1,548 sf, attached 2-car garage) at $3,150; **6151 Oram St #101** (75214; 2BR 1,699 sf, attached garage) at $3,975; **5705 Live Oak St #B** (75206) at $3,250. All are over the ~$2,400 townhome ceiling.
- Every other HAR row in range was already in an earlier sweep or this log (for example 1100 N Zang #307, 830 N Zang #1303, 2175 Tucker #2102, 4703 Columbia #104, 10030 Garland Rd rows, Las Brisas Hills, Villas of Cottonwood Creek, 270 Legends Dr, 432 Josephine St and 525 Ranch Trl #146), or it was a 1900s–1980s house/fourplex, a 3BR+, or over the cap.

### Gyms and supplement stores
- **Body Machine Fitness Uptown** (2626 Howell St Ste 110; opened Nov 14, 2026, per its official page) and **JETSET Pilates Uptown** (3220 McKinney Ave) are class studios, the category already turned down. **My Gym Dallas White Rock** (718 N Buckner Blvd) is a children's gym with a Jan 12, 2027 grand opening. None were added.
- **Crystal Flower Health & Wellness** (Grapevine; herbs, vitamins, red-light therapy), **Lean Kitchen** (Colleyville meal prep; December opening) and **The B-12 Store** (injection kiosks) are not pre-workout specialty stores. HercSupps (Melissa location outside the area; Richardson already mapped), Bemoxie and Redefined Physique (Irving; still only an Instagram "coming soon" post) were already reviewed in this log. No new store was added.

### Notes
- Dedup: none of the candidates above is on any layer.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-05 (America/Chicago) — daily update

Daily pass one day after Dec 4. `git pull` showed main already up to date. This was a lighter sweep than earlier days: web searches for new January-2027 Dallas 2BR garage listings and new independent supplement stores, with results deduped against this changelog and index.html. Plano excluded. Rules unchanged ($2,100 baseline, $2,200 apartment cap incl. mandatory fees, community garage for apartments, private garage for townhomes, 2BR, 1,100 sf+).

**Nothing was added: no housing card, gym or supplement store.** Nothing removed or changed. L2 stays **53**, gyms **96**, supplement stores **63**. housing-photos.js unchanged. HAR was not re-fetched today (403 to direct requests on prior days).

### Checked and not added (housing)
- **Alara Uptown** (2990 Blackburn St, 75204) #4139, 2BR 1,100 sf, $2,721 + ~$252 monthly fees, avail Jan 24 (brightplace aggregator, Nov 19): over cap.
- **L2 Uptown** (2828 Lemmon Ave E) #3155, 1,085 sf, $2,940: under 1,100 sf and over cap.
- **MAA Abbey** (2525 Worthington) #304, 1,700 sf townhome-style, $3,565 base, Jan 15: far over budget even for townhomes.
- **MAA McKinney Avenue** (2815 Allen St) #1-276, 1,105 sf, $2,710, Jan 28: over cap.

### Gyms and supplement stores
Search surfaced Bemoxie (Dallas and Mesquite), Luxx Sports Nutrition and Ultimate Sports Nutrition; all are already mapped or previously reviewed in this log. No new gym or store found.

## 2026-12-04 (America/Chicago) — daily update

Daily pass one day after the Dec 3 update. `git fetch` showed main at 9881d2a (the Dec 3 update), in sync with origin, with no newer commits. I looked only for new listings, units and businesses and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Coppell, Las Colinas/Irving, Grapevine and nearby areas. **Plano was excluded.** Housing rules are unchanged from Nov 28 – Dec 3: 2BR, at least 1,100 sf, a $2,100 baseline and $2,200 hard cap for apartments and condos (mandatory fees and any garage charge counted), a community parking garage for apartments, a private/attached garage for townhomes (up to about $2,400 with the overage flagged), actual unit rows, face rent, and pets allowed. Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337.

Sources:
- Direct box requests to HAR returned HTTP 403 again today (PerimeterX "Access to this page has been denied"), so HAR rental pages were loaded through the web fetcher (first results page per ZIP). Covered: priority ZIPs 75202, 75203, 75208, 75212, 75214, 75218 and 75226, plus 75201, 75204, 75206 and 75219, and the suburban ZIPs 75056 (The Colony), 75057/75067 (Lewisville), 75001 (Addison), 75019 (Coppell), 75038/75039/75063 (Irving/Las Colinas) and 76051 (Grapevine). Rows were diffed against the saved Nov 30 and Dec 3 sweeps and every address in this changelog. 75207, 75215, 75238 and 75246 were not re-fetched today.
- Official sites and listing aggregators (Rent.com, dallashighriseapartments.com, The National Residences) were read for the new-community check.

**Nothing was added this pass: no housing card, no gym and no supplement store.** Nothing already on the map was removed or changed. Orange L (L2) stays **53**. Gyms stay **96**. Supplement stores stay **63**. housing-photos.js is unchanged.

### Status of existing cards (no change made)
- **2525 Champagne Dr, Irving** still does not appear in HAR's 75038 rental results (pending since Nov 30). Card left in place; treat it as likely unavailable.
- Still listed on HAR today: **130 Barrington Ln**, Lewisville ($2,195, Active), **4703 Columbia Ave #104** ($2,200, Active) and Eastlake Residences rows (10030 Garland Rd; #0203 2BR 1,294 sf at $2,299).

### Checked and not added (housing)
- **Lone Star Gas Lofts** (300 S St Paul St, 75201; new to this log): 1931 Art Deco conversion with an attached limited-access garage. dallashighriseapartments.com (checked Nov 24) shows 2BR N0202, 1,377 sf, $2,058, ready Dec 5. The official site (lsglofts.com) publishes no unit rows, so that unit is not corroborated. Rent.com lists only B07 (1,169 sf) at $2,450. Apartments.com (per dallashighriseapartments) says required monthly fees of $83 or $162 apply, and garage parking is extra at an unpublished price, so N0202 would be about $2,141–$2,220 before the garage, at or over the $2,200 cap. About half the homes carry income limits under the City of Dallas program. The official finish description (granite, black-on-black appliances) is below the reference finish level. Not added.
- **The National Residences / The Drever** (1401 Elm St, 75202; new to this log): official 2BR rows start at $3,264 total (B3, 1,324 sf). Over the cap.
- **701 E Main St #22107, Lewisville 75057** (Ellis at Old Town; 2026 townhome, 2/2.5, 1,319 sf, $2,525): over the ~$2,400 townhome ceiling. Not added.
- **1100 N Zang Blvd #307, 75203** (2023, 2BR 1,277 sf, $2,299) and **830 N Zang Blvd #1303, 75208** (2020, 2BR 1,150 sf, $2,399): over the $2,200 apartment cap. **2175 Tucker St #2102, 75214** rose from $2,156 to $2,180; it was already reviewed.
- **4021 Winter Park Ln, Addison 75001** (1980 single-family house, 2BR 1,371 sf, $2,400): a detached house, not apartment or townhome stock. Not added.
- Las Brisas Hills rows (4234 Cuesta Dr, 2606 Encina #2, 2625 Encina Dr #4, 4371 Madera Rd #4; 1981–1984) and 408 Santa Fe Trl #61 (Riverwalk, 1986) are in complexes already turned down. Every other row in the swept ZIPs was already in the Nov 30 / Dec 3 sweeps or this changelog, or was a 1920s–1980s house/fourplex, a 3BR+, or over the cap.

### Gyms and supplement stores
No gym or supplement store was added this pass.
- **Bishop Arts Fitness** (233 Sunset Ave, 75208; new to this log): the official site describes a coach-led group and personal-training gym (barbells, Rogue rig, Echo bikes, rowers; Mon–Fri 5:30am–7:30pm, Sat 7am–2pm). It is a class/coaching facility, not an open gym, the same category turned down for BMF and LiftHER. Not added.
- **Oak Cliff Muscle Factory** (408 W Jefferson Blvd Suite 200): still no official page; third-party directories only (GymGazette, BestProsInTown). Left off as on the earlier pass.
- **Padel Haus Dallas** (1500 Dragon St) has only a "December 2026 target" from a third-party blog, so no opening is claimed. **Crunch Golden Triangle** (Fort Worth, opened Dec 3) is outside the mapped area.
- Supplement searches turned up only mapped or already-reviewed stores (Bemoxie, 5 Star, Ultimate Sports Nutrition, Alpha Fuel, JSN, Total Nutrition) and chains. **PWDRS** (5055 Norwood Rd #567831) has a mailbox-style suite number and no storefront evidence. Not added.

### Notes
- Dedup: none of the candidates above is on any layer.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-12-03 (America/Chicago) — daily update

Daily pass three days after the Nov 30 update. `git status` showed main at f5f5f66 (the Nov 30 update), in sync with origin, with no newer commits. **There are no Dec 1 or Dec 2 entries: no daily update was run or committed on those days.** I looked only for new listings, units and businesses and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Coppell, Las Colinas/Irving, Grapevine and nearby areas. **Plano was excluded.** Housing rules are unchanged from Nov 28–30: 2BR, at least 1,100 sf, a $2,100 baseline and $2,200 hard cap for apartments and condos (mandatory fees and any garage charge counted), a community parking garage for apartments, a private/attached garage for townhomes (up to about $2,400 with the overage flagged), actual unit rows, face rent, and pets allowed. Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337.

Sources:
- HAR rental search pages were fetched directly from the box today (they returned HTTP 200, unlike Nov 29–30), using the same parser as before. The sweep covered the priority townhome ZIPs 75202, 75203, 75208, 75212, 75214, 75218 and 75226, plus 75201, 75204, 75206, 75207, 75215, 75219, 75238 and 75246, and the suburban ZIPs 75056 (The Colony), 75057/75067 (Lewisville), 75001 (Addison), 75019 (Coppell), 75038/75039/75063 (Irving/Las Colinas) and 76051 (Grapevine). New rows were checked against every address already named in this changelog or on the map.
- HAR detail pages and NTREIS copies (Weichert, Roots, Rent.com, Coldwell Banker, RentHop, rdesk, HotPads, Rentable, mapliv) were used for pets, parking and status. Apartments.com, RentCafe, Point2 and Apartment List were read through search results for the new-construction check.

**Nothing was added this pass: no housing card, no gym and no supplement store.** Nothing already on the map was removed or changed. Orange L (L2) stays **53**. Gyms stay **96**. Supplement stores stay **63**. housing-photos.js is unchanged.

### Status of existing cards (no change made)
- **2525 Champagne Dr, Irving** (on L2 since Nov 24; "For Rent Under Contract - P" on Nov 30) did not appear in today's HAR 75038 rental results. The card was not edited or removed; treat it as likely unavailable unless it reappears as active.
- Still active on HAR today: **130 Barrington Ln**, Lewisville ($2,195), **4703 Columbia Ave #104** ($2,200), **2080 Kelly Ave #108** ($2,395) and Eastlake Residences rows (10030 Garland Rd, e.g. #0203 at $2,299).

### Checked and not added (housing)
- **5948 Lost Valley Dr, The Colony 75056** (Cascades at the Legends; 2009 townhome, 2/2.5 + loft, 1,629 sf, attached 2-car garage, $2,400, available Dec 20; MLS 21436686, listed Dec 1): **No pets** (Weichert's NTREIS copy: "No Pets Allowed", restrictions "No Pets No Smoking No Sublease"; Roots and Rent.com agree). Fails the pets rule. It is also at the ~$2,400 townhome ceiling and in the same community that was turned down on Nov 23–24 for dated finishes.
- **1604 Choteau Cir, Grapevine 76051** (Marina Del Rey Townhouses; 1973, renovated 2022, 2/2.5, 1,300 sf, 2-car rear garage, $2,150, available Dec 1; MLS 21423792): Rent.com's copy of the listing says **No Pets**. Fails the pets rule.
- **655 Cimarron Trl #655, Irving 75063** (Tree Top III Condos, Valley Ranch; 1985, 2/2, 1,275 sf, 1-car garage, $2,300; MLS 21346572): over the $2,200 condo cap, listed as **furnished**, and in the same 1985 Valley Ranch condo stock that was left off earlier on quality. Pets: cats/dogs OK per HAR. Not added.
- **3314 Douglas Ave #205, Dallas 75219** (Benson Place Condo, Oak Lawn; 1984, 2BR, 1,451 sf, $2,299, just listed; MLS 21445505): over the $2,200 condo cap; HAR parking shows only "Additional Parking" with no garage; listed furnished. Not added.
- **1819 N Fitzhugh Ave A, Dallas 75204** (Old East Dallas / College Hill; 2005 townhome, attached 2-car garage, gated): **3BR**, outside the 2BR spec, so it is a lead only. The HAR record is stale (Keyrenter, MLS 14732669, "Listing last updated Jan 2, 2022"). Current listings disagree on price: Rent.com/Rentable show $2,250 (3/2.5–3, 1,375 sf, pets "please inquire"), while HotPads shows $1,990 with a quick-move-in special and "listed May 30". Because the price is unconfirmed and it is not a 2BR, it was not added.
- **4620 San Jacinto B, 75204** (1983 townhome, $1,700): HAR parking is common/street/lot with no garage. Already noted on an earlier pass. Not added.
- New-construction check (Taco Street Locating's Nov 2026 list plus Apartment List / Apartments.com): **Emblem Ravine** (3500 W Colorado Blvd, 75211) 2BR from $2,048 (B1 1,062 sf), with covered carports and no parking garage. Fails the garage rule. **The Finch** (1710 Morrell Ave, 75203) has only 924 sf 2BR plans, which are under 1,100 sf. **The Oliver** (2750 N Haskell Ave, 75204) has 2BR of 1,100 sf or more from $3,635 (B2 1,108 sf). Over the cap. **Modera St. Paul** and **The Alton** were already turned down for being over the cap. **Parkview Turtle Creek** (20-story luxury high-rise) was not priced this pass. The Luxe at Las Colinas is a 55+ community. None added.
- Other new HAR rows in the priority and Uptown/Oak Lawn ZIPs were 1920s–1960s duplexes and fourplexes, or 1960s–1980s condos in 75206/75219 (Birchbrook, Veneto, Tuscany, Arbor Court, Bella Gardens, La Espada, 3883 Turtle Creek #418 at $2,300) with no garage, below the quality bar or over the cap. Suburban rows were already reviewed (Lost Valley/Stone Mountain, Las Brisas Hills, Villas at Valley Ranch, Riverwalk, 300 Canyon Ln) or were 3BR townhomes (217/241 Barrington Ln, 1920/1933 Argyle Ln, Lewisville; 840 Creekside Dr; 5932 Lost Valley Dr; 2621 Amherst Ct and 4220 Madera Rd, Irving), which are leads only. No new 2BR townhome of 2015 or later at or under about $2,400 turned up in 75202, 75203, 75208, 75212, 75214, 75218 or 75226.
- $2,100–$2,200 near-misses this pass: none that met the other criteria.

### Gyms and supplement stores
No gym or supplement store was added this pass.
- **BMF Uptown Dallas** (2626 Howell St Suite 110, 75204) is now open per its official page. It was already turned down earlier as a coached class studio rather than an open gym. No change.
- **Elevate Fitness** (4885 Alpha Rd Suite 110, Farmers Branch 75244) opened a new space, with a grand opening on Nov 14, 2026 per its official blog. It is a personal-training-only facility, not an open gym. Not added.
- Supplement searches (Dallas, Oak Cliff, Irving, Carrollton, Farmers Branch, Grand Prairie, Garland, Lewisville, Grapevine) returned only already-mapped stores (Luxx Sports Nutrition, Bemoxie, Alpha Fuel, Total Nutrition) or chains. **All Star Nutrition TX** stocks Blackmarket and Alpha Supps pre-workouts, but its stores are in Pharr and Harlingen, outside scope. **Orbit Supplements** is in McKinney, outside scope. No new in-scope independent storefront with a sourced multi-brand pre-workout selection.

### Notes
- Dedup: none of the candidates above is on any layer (L2, APT, TH, THG, budget, Grapevine, gyms, studios, supplements).
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-30 (America/Chicago) — daily update

Daily pass one day after the Nov 29 update. `git pull` showed main at d6481e5 (the Nov 29 update) with no newer commits. I looked only for new listings, units and businesses and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Coppell, Las Colinas/Irving and nearby areas. **Plano was excluded.** Housing rules are unchanged from Nov 28/29: 2BR, at least 1,100 sf, a $2,100 baseline and $2,200 hard cap for apartments and condos (mandatory fees and any garage charge counted), a community parking garage for apartments, a private/attached garage for townhomes (up to about $2,400 with the overage flagged), actual unit rows, face rent, and pets allowed. Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337.

Sources:
- HAR loaded through the web fetcher (direct box requests still return HTTP 403). The rental sweep covered the priority townhome ZIPs 75202, 75203, 75208, 75212, 75214, 75218 and 75226, plus 75204, 75206, 75219 and 75238. The 75203/75204/75206/75208/75214/75219 pages were diffed row by row against the saved Nov 29 pages. 2BR-filtered HAR pages were also checked for The Colony 75056, Lewisville 75057/75067, Addison 75001, Coppell 75019 and Irving 75038/75039/75063. HAR's 75208 community list was used to recheck Bishop Arts / West Dallas apartment communities.
- Apartments.com was not needed for a decision today; its LTD West Commerce page was read only through search results.
- Official community sites (The Caroline, LTD West Commerce), Coldwell Banker / Estately / Rent.com (NTREIS copies) and Apartment Guide were used for unit rows and terms.

**Nothing was added this pass: no housing card, no gym and no supplement store.** Nothing already on the map was removed or changed. Orange L (L2) stays **53**. Gyms stay **96**. Supplement stores stay **63**.

### Status flag on an existing card (no change made)
- **2525 Champagne Dr, Irving** (on L2 since Nov 24): HAR's 75038 2BR rental page on Nov 30 shows it as **"For Rent Under Contract - P"** (pending) at $2,400. The card was not edited or removed; it should be treated as likely unavailable unless the listing returns to active.
- Other mapped HAR units still show active: 130 Barrington Ln, Lewisville ($2,195) and 4703 Columbia Ave #104 ($2,200). Eastlake Residences rows (10030 Garland Rd) are still listed.

### Checked and not added (housing)
- **300 Canyon Ln, Irving 75063** (Valley Ranch; 1985 townhome, 2/2.5, 1,621 sf, attached 1-car garage, $2,250, HOA $240/yr; MLS 21407784, new to this log): not added. Rent.com's copy of the listing says **No Pets**, so it fails the pets rule. The listing has been up since Oct 12, and the agent's HAR profile shows the record as "Sold 11/16/2026" while the rent page still says Active, so its status is also inconsistent.
- **525 Ranch Trl #146** ($2,195, 1,415 sf) and **517 Ranch Trl #127** ($2,099, 1,189 sf), Irving (Villas at Valley Ranch; 1985 condos): same complex as 529 Ranch Trl #152, which was turned down because MLS parking is common lots with no garage. These rows document no garage either. Not added.
- **251 S Mill St #330, Lewisville 75057** (2018 condo, 2/2, 1,642 sf): $2,250 is over the $2,200 condo cap. Not added.
- **The Caroline** (1400 W Commerce St, 75208): rechecked because HAR now shows 2BR "from $2,130". The official floor-plan page shows that the low rows are under 1,100 sf (B3PFC 1,027 sf and B180 1,085 sf at $2,329 total). The 1,100 sf and larger plans start at $2,454 (B2PFC 1,116 sf) and run $2,644–$3,484 total. No material change, still over the cap.
- **LTD West Commerce** (305 W Commerce St, 75208): the official site still lists only B1 1,074 sf rows (#112/#150 $1,905.50 total, #312 $1,955.50; under 1,100 sf). Apartment Guide shows B2 1,121 sf rows #256/#261/#446 at $1,900–$2,003 and B3a #301 1,368 sf at $2,170 (Jul 8). The official site does not show those units, so they are not corroborated. Apartments.com's renter rating is 2.8 (12). Not added.
- **2933 Shelby Ave, 75219** reappeared as new against Nov 29. It was already turned down Nov 25 (1973 condo, $2,300, over the condo cap).
- HAR diffs against Nov 29 found no other new 2BR rows at $1,700–$2,450 and 1,050 sf or more in 75203, 75204, 75206, 75208 or 75214. 75202 had only 1BR rows plus one 840 sf 2BR. In 75226 the only 2BR rows were 4703 Columbia #104 (already on L2) and 431 Exposition Ave ($3,000). 75212 had only 3–8BR rows. 75218 and 75238 had 1940s–1980s houses and fourplexes plus Eastlake Residences (already on L2).
- Suburban 2BR pages turned up only rows already reviewed: 5960 Lost Valley Dr / 5980 Stone Mountain Rd (The Colony), 2925 Saint Andrews Dr and 130 Barrington Ln (Lewisville), 270 Legends Dr (still pending), the 449 Harris St Windance condos (Coppell), 2464 Southcourt Cir, 2521 Rue De Ville and the Las Brisas Hills condos (Irving), and Grand Treviso #466 (1,092 sf). Over the window or not townhome/apartment stock: 802 Milton Way, Coppell ($2,900), 4444 Jardin St, Irving ($2,450), 610 Via Ravello #201 ($3,500) and 330 Las Colinas Blvd E #1006 ($2,900); 1981–1985 Coppell single-family houses and a duplex. 15831 Breedlove Pl #118, Addison is $2,890 and under contract.
- Other HAR 75208 communities are over the cap or have no 2BR of 1,100 sf or more: **Kessler Bluffs** (1000 Fort Worth Ave, 2023) 2BR $2,750–$3,222; **Uniti Bishop Arts** 2BR $2,500; **Magnolia on Zang Two** $2,235+ (gated carports, turned down earlier). **Forma at the Park** is a 1965 property, below the reference finish level. Treehaus, Bishop Highline, Bishop Flats, Madison at Bishop Arts, Victor Prosper II, Infinity on Yorktown, 212 Melba and 411 W Commerce list only studios and 1BRs.

### Gyms and supplement stores
No gym or supplement store was added this pass.
- New-opening searches turned up nothing in scope. HercSupps Richardson (opened Nov 2025) and Bemoxie are already mapped. **Fitness Store by Bella & Co.** (7526 Main St, Frisco; opened Nov 20, 2026) is a home-gym equipment showroom that also sells protein, not a pre-workout specialty shop. The **LSKD 1% Better Hub** at the Omni was a one-day Nov 21 pop-up.
- Gyms: **Archon Weightlifting** (East Dock, 900 E Clarendon Dr Suite 180, 75203) is a coached-class weightlifting club with a free Saturday open mat. It was already reviewed on Nov 26 with no official equipment list. **LiftHER** was turned down earlier as a women-only class studio. Nothing new qualified.
- An Irving/Lewisville/Carrollton/Oak Cliff search for independent supplement stores returned no new storefront with a sourced multi-brand pre-workout selection.

### Notes
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-29 (America/Chicago) — daily update

Daily pass one day after the Nov 28 update. `git pull` showed main at f0effe2 (the Nov 28 update) with no newer commits. I looked only for new listings, units and businesses and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Coppell, Las Colinas and nearby areas. **Plano was excluded.** Housing rules are unchanged from Nov 28: 2BR, at least 1,100 sf, a $2,100 baseline and $2,200 hard cap for apartments and condos (mandatory fees and any garage charge counted), a community parking garage for apartments, a private/attached garage for townhomes (up to about $2,400 with the overage flagged), actual unit rows, face rent, and pets allowed. Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337.

Sources:
- HAR loaded through the web fetcher. The 2BR rental sweep covered the priority townhome ZIPs 75202, 75203, 75208, 75212, 75214, 75218 and 75226, plus 75204, 75206, 75219 and 75238. HAR's 75226 community list was used to find Deep Ellum apartment communities not reviewed before.
- Apartments.com timed out through the web fetcher and returned "Access Denied" to the box browser, so it could not be used today.
- Official and manager pages (LiveBH, Willow Bridge, Bishop Ridge, RentCafe) plus brightplace, ApartmentRatings and Apartment Finder were used for unit rows, fees and reviews.

**Nothing was added this pass: no housing card, no gym and no supplement store.** Nothing already on the map was removed or changed. Orange L (L2) stays **53**. Gyms stay **96**. Supplement stores stay **63**.

### Checked and not added (housing)
- **Sylvan Thirty** (750 Fort Worth Ave, Dallas 75208; built 2014, 201 units, BH Management): the official BH B3 page shows 2/2.5, 1,268 sf, #0206 at **$1,797 total** and #0332 at $1,910 total, both available now. BH's totals include required monthly charges. B2 (1,162 sf) is "call for info", and B1 is 1,084 sf (under 1,100). Official special: January rent free on new leases; face rent is used. The official features list a parking garage and underground parking, and ApartmentRatings lists reserved, gated garage spaces. Apartments.com lists a $75/mo parking fee, which would put #0206 at about $1,872. Official 2026 photos show renovated interiors: two-tone shaker cabinets, white quartz, stainless appliances and plank floors. Pets: 2 max, $25/mo pet rent, with a breed list (Apartment Finder). **Not added on upkeep:** ApartmentRatings is 3.9 (118). Reviews from 2025–2026 describe repeated elevator outages, garage gates left open, car break-ins, and all four tires stolen from one car. Older reviews describe flooding in the garage. That is the same pattern that kept The Element, Lakeside Lofts and Mosaic off.
- **Factory Design District** (120 Turtle Creek Blvd, 75207; 309 units, Willow Bridge): Staycio (verified Nov 3) lists B4 1,113 sf $1,820, B8 1,209 sf $1,867 and B9.2 1,364 sf $2,122. Some plans are income-qualified. Apartments.com says garage parking is free. **Not added on upkeep:** brightplace scores building quality 2.2 and maintenance 2.5 (200+ reviews). Reviews describe long elevator outages, garage-gate failures, pet waste in stairwells and pests. Apartments.com renter rating is 3.1 (9).
- **The Bowie at Bishop Ridge** (405 N Ewing Ave, 75203; 2025): B1 2/2 is 1,102 sf, about $2,099 (Realtor.com). The official page says parking is one unassigned surface space per home. Fails the garage rule.
- **The Parker at Bishop Ridge** (800 Comal St, 75203; new): the only 2BR is B1 at 1,014 sf (under 1,100). Parking is covered/open surface. Not added.
- **Marquis on Gaston** (2752 Gaston Ave, 75226; 1995, 18 three-story buildings, CWS): RentCafe shows 2/2 1,139 sf #16-01631 at $1,843+ base, with a multilevel garage and pets allowed (breed list). RentCafe rating is 4.5 (72). **Not added on quality:** 1995 garden-style walk-up buildings with wood-burning fireplaces and built-in bookcases. W/D connections are the standard feature. Noise is rated 3.5, and reviews mention an overcrowded garage. Finishes are below the four reference listings.
- **Deep Ellum communities not reviewed before** (from HAR's 75226 list). All are over the cap for 2BR at or above 1,100 sf:
  - **Juniper** (4003 Commerce St, 2025): 2BR from $2,670.
  - **2800 Taylor** (2024): 2BR $2,802–$3,653 total.
  - **The Willow** (3900 Commerce St, 2023): 2BR from $2,379 total; 1,148 sf at $2,762.
  - **The Case Building** (3131 Main St): 2BR base $2,671+, plus $75 garage.
  - **The Hamilton** (2525 Elm St): 2BR from $2,711.
  - Not priced: Mitchell Lofts, Futura Lofts, Deep Ellum Lofts, Continental Lofts and Adam Hats Lofts list only 1BR price ranges on HAR (1913–2000 buildings).
- **HAR rows** compared with the Nov 28 files:
  - 75202, 75203, 75208 and 75214 showed no new qualifying rows.
  - New in 75204:
    - 4845 Swiss Ave #303: 1923 building, 1,085 sf.
    - 4315 Munger Ave: 1-story house, 6 photos.
    - 4136 Cole Ave #4: 1960 building, $2,295.
  - 75206 and 75219 rows are 1920s–1980s condos and fourplexes with no garage; 4116 Rawlins #302 is 1,078 sf.
  - 75212 townhomes (1140 Manacor Ln $2,999, 1074 Manacor Ln $3,100) are 3BR and over the ~$2,400 ceiling.
  - 75218 and 75238 had only 1940s–1980s houses and fourplexes, plus Eastlake Residences rows (already on L2).

### Gyms and supplement stores
No gym or supplement store was added.
- **StackFit Pro** (1540 E Belt Line Rd, Coppell): a directory listing shows 24-hour hours, but the linked website returned 404. No official equipment list could be verified. Not added.
- **ARC Nutrition** (4040 W Royal Ln Ste 100, Irving): it shares a suite with Stem-Kine and Aidan Products, and its listed hours are Mon–Fri 8–5. It looks like a supplement maker's office, not a retail pre-workout shop. Not added.
- Dallas County supplement directory results were stores already mapped or reviewed (Bemoxie, 5 Star, Ultimate Sports Nutrition, JSN, Alpha Royal, GNC) or Herbalife nutrition clubs (The Pink Spot Nutrition, Sweet Cactus Nutrition). HIGH LIFE DISTRIBUTIONS (735 N Westmoreland Rd) is a weight-loss product seller open Fri–Sun with no sports-supplement evidence. None added.

### Notes
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-28 (America/Chicago) — daily update

Daily pass one day after the Nov 27 update. `git fetch` showed main at 7fc0006 (the Nov 27 update) with no newer commits. The unmerged `cursor/*` branches were checked and none mention any property added today. I looked only for new listings, units and businesses and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Coppell, Las Colinas, Grapevine and nearby areas. **Plano was excluded.**

Sources:
- HAR loaded through the web fetcher (direct box requests still return HTTP 403). The 2BR sweep covered the priority townhome ZIPs 75208, 75214 and 75203; 75202 and 75218 timed out.
- Apartments.com search pages loaded, but property pages timed out.
- Official RentCafe-based floor-plan pages, Peek, brightplace and Apartment List were used for unit rows.

Housing rules unchanged:
- 2BR, at least 1,100 sf.
- $2,100 baseline and $2,200 hard cap for apartments and condos, with mandatory fees and any garage charge counted (Nov 20 rule).
- Apartments need a community parking garage. Townhomes need a private/attached garage and may run to about $2,400 with the overage flagged.
- Actual unit rows and face rent only.

**One apartment card was added to the orange L layer. No gym or supplement store was added.** Nothing already on the map was removed or changed.

### Added (orange L)
1. **The Langford**: 200 W Commerce St, Dallas 75208 (Trinity Groves / West Dallas edge; built 2020, 315 units, 4-story wrap)
   - Official site, Nov 28. Totals include base rent plus $149.15/mo in mandatory fees:
     - B2a #347: 1,154 sf, **$2,033.15** total (base $1,884) on a **6-month** term, available now.
     - B2a #356: 1,154 sf, **$2,141.15** total (base $1,992) on an 18-month term, **available Jan 7, 2027** (January confirmed).
     - B2 #237: 1,151 sf, $2,164.15 total (base $2,015) on a 17-month term; RentCafe shows it available Dec 8.
     - Not used: B1 is 1,067 sf (under 1,100). B4 is 1,226 sf from $2,229+ (over the cap).
   - Parking:
     - Reserved parking is $65/mo per rentable.co. With it, #347 is about $2,098 and #356 about $2,206 (over the cap).
     - Whether unreserved garage parking is free was **not confirmed**. #356 fits the cap only if it is.
   - Special: rentable.co shows "Look and Lease 11/27–11/30, 8 weeks free". It is not netted out.
   - Parking type: community parking garage (structured deck). The official site does not describe parking. Evidence:
     - The Esri aerial at the address point shows a central multi-level deck, with cars on the roof level, wrapped by the building.
     - A RentCafe resident review (Apr 2025) mentions the "4th floor of garage".
   - Quality:
     - Official finishes: quartz, stainless appliances, floor-to-ceiling windows, in-unit W/D, walk-in closets.
     - Official MLS-style photos of units 255 and 443 (some of 255 virtually staged) show navy-and-wood two-tone cabinets, white quartz, matte-black fixtures, wood-look plank floors, a glass shower and a built-in closet system. These are close to the Maple District Lofts / The Griffin finish level.
     - brightplace: building quality 4.4, management 4.6, maintenance 4.6, overall 3.4 (noise and pet-waste complaints). RentCafe: 4.5 from 14 reviews.
   - Views: "Downtown Dallas Views" is an official feature in select units but is **not verified** for #347 or #356. The #347 listing mentions a pool view. There is a sky lounge with skyline views.
   - On-site fitness center with a cardio studio. It is not a serious outside gym; the nearest mapped one is Hunger in the Wild, about 1.6 mi.
   - Downsides:
     - Walk Score is 52 on RentCafe (49 on rentable.co); Transit 48, Bike 61. The area is car-dependent.
     - The aerial shows salvage/industrial yards to the west and construction lots to the north, so the block is industrial-edge.
     - The cheapest row is a 6-month term.
   - Pets (official): cats and dogs, max 2, $400 non-refundable fee and $25/mo per pet. Lucy would need an assistance-animal accommodation (not assumed).
   - Straight-line distances: Skyline Trinity (APT) about 0.5 mi, The Griffin about 1.3 mi, Hunger in the Wild about 1.6 mi, Luxx Sports Nutrition about 2.2 mi, 605 W Page Ave about 2.4 mi, Planet Fitness 12th St about 2.5 mi.
   - Pin: Esri PointAddress for 200 W Commerce St (score 100, reverse geocode matches), 32.7740965, -96.8244642.
   - Commute: ~16 min est. from 9.2 mi straight-line to Tower 909 (≈1.72 min per straight-line mile). Not a live driving time.
   - Photo: official floor-plan gallery kitchen photo from unit 443 (resource.rentcafe.com), labeled as not a listed unit.
   - Sources: [official B2a](https://www.thelangforddallas.com/floorplans/b2a), [official amenities](https://www.thelangforddallas.com/amenities), [RentCafe](https://www.rentcafe.com/apartments/tx/dallas/the-langford-by-arium/default.aspx), [rentable.co](https://www.rentable.co/dallas-tx/the-langford), [brightplace](https://www.brightplace.ai/property/tx/dallas/the-langford), [dallasapartmentbuildings.com](https://dallasapartmentbuildings.com/places/the-langford/).
   - Reason: a 2020 garage-wrap building with strong building and management scores and two 1,154 sf units under the cap, one with confirmed January availability. Flags: the 6-month-term price, unconfirmed parking cost, and an industrial-edge location.

### Checked and not added (housing)
- **The Crosby** (400 S Hall St, 75226; 2019, 336 units). Not added: rows conflict by about $250 and building quality is low.
  - Official totals (base + $55 mandatory): B1 #354, 1,104 sf, $1,983 (13-mo, available Jan 24, 2027); B2 1,133 sf #238 $1,993 and #245 $2,098. Covered garage on every floor.
  - brightplace shows the same units about $250 higher (B1 $2,240, B2 $2,277–2,447).
  - brightplace building quality 2.8, with garage break-ins, elevator outages and a broken gate.
- **Ambrose** (2901 Indiana Blvd): Farmers Branch plan, 1,256 sf, $1,990 total (15-mo, Dec 11), garage $25. Built 2008 and renovated 2024; ApartmentRatings 3.2 with elevator and garage-security complaints. Not added on quality.
- **The Continental** (1810 Commerce St): 2E C-0722, 1,326 sf, $1,978 total, plus garage $100–175. Same Mercantile Place complex as The Element / The Merc (turned down earlier). Reports of an about-40-car garage break-in in 2024; Google 3.3. Not added.
- **Skyline Farmers Market** (Weidner, 2016): B1 1,107 sf $1,665 total, B6 1,348 sf $2,030, but parking is a paid add-on and brightplace building quality is 1.5 (pests, mold). Not added.
- **Marquis at Texas Street**: 2D-R 1,167 sf $2,017–2,047 with a free same-floor garage space, but brightplace building quality is 2.1 (elevator outages, mold, break-ins). Not added.
- **Hall Street Flats** (1,148–1,295 sf, $1,925–2,020 + amenity fee; building quality 2.9, roaches): not added.
- **Westerly** (1,102–1,110 sf, $1,865–1,925 + $179 fees; building quality 1.9): not added.
- **Zang Triangle** (Hickory 1,167 sf $1,879–1,899; building quality 2.9, elevators and trash): not added.
- **Luxia Swiss Ave**: the 1,160 sf B3 is no longer on the official site, and B4 is 1,086 sf. Not added.
- **1900 Pacific**: B2A at $2,212 is an affordable-housing row; market B2/B3 is $2,482+ plus garage $105–150. Over the cap.
- Over the cap or too small:
  - Over the cap: Modera St. Paul (1,100+ sf plans from $2,365), Harvest Lofts (Akard 1,163 sf $2,399), East Quarter (2BR $3,927+).
  - Too small: The Galbraith (2BR 860 sf) and East 9th (872–929 sf).
  - Statler Residences: Monaco 1,158 sf has no price, and the garage is $120–200.
- HAR priority ZIPs (75208, 75214, 75203): no new qualifying townhome. 7207 Gaston Ave #903 (2023) is $3,200. 6238 Winton St is a 1984 duplex at $2,395 with no garage stated.

### Gyms and supplement stores
No gym or supplement store was added.
- Gym searches (Dallas, Design District, Deep Ellum, Oak Cliff, Irving, Lewisville, Coppell, Grapevine, Addison) only turned up gyms already mapped or already reviewed (Absolute Recomp ×3, Hunger in the Wild, Dallas Barbell).
- Supplement searches in Grapevine, Irving, Coppell, Lewisville, Addison, The Colony and Carrollton only turned up stores already mapped (Alpha Fuel Nutrition, Fit Core, Ultimate Sports Nutrition) or chains (GNC, Total Nutrition).

### Notes
- Dedup: The Langford was not on any layer (L2, APT, TH, THG, budget, Grapevine), in any earlier changelog section or on any unmerged branch. Counts: L2 53 (was 52), gyms 96, supplement stores 63.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-27 (America/Chicago) — daily update

Daily pass one day after the Nov 26 update. The Nov 26 changelog had been pushed only to the branch `cursor/daily-map-2026-11-26-031f`, so that commit was cherry-picked onto main first and used for dedup. I looked only for new listings, units and businesses and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Coppell, Las Colinas and nearby areas. **Plano was excluded.** HAR's rental search loaded today through the web fetcher (direct requests from the box still returned HTTP 403). The 2BR HAR sweep covered 75201, 75203, 75204, 75206, 75207, 75208, 75214, 75215, 75218, 75219, 75223, 75226, 75228, 75246, 75019 and 75001; 75202, 75212 and 75039 timed out. Townhome search was concentrated on Downtown and its edges, Bishop Arts / North Oak Cliff and White Rock Lake. Apartments.com timed out on every request. Housing rules unchanged: 2BR, at least 1,100 sf, a $2,100 baseline and the $2,200 hard cap for apartments and condos, a community parking garage for apartments (a private/attached garage for townhomes, which may run to about $2,400 with the overage flagged), actual unit rows, and face rent. **One townhome card was added to the orange L layer. No gym or supplement store was added.** Nothing already on the map was removed or changed.

### Added (orange L)
1. **2080 Kelly Ave #108**: Skyline Condominiums, 2080 Kelly Ave #108, Dallas 75215 (The Cedars; new 12-home building, built 2026)
   - $2,395/mo, 2/2.5, 1,199 sf, 4 levels (NTREIS MLS 21403995 via Coldwell Banker, Estately and ByOwner; active on HAR's 75215 search Nov 27). Listed Oct 5, 2026, about 52 days on market, no price change. **$295 over the $2,100 baseline**, just under the ~$2,400 townhome ceiling. Lease 12 months, deposit $2,595, tenant pays electric and gas, HOA type none, no monthly fees listed. January 2027 start is **unknown** (only "available Oct 5" is stated). No special.
   - Parking type: private attached 1-car garage (MLS: attached, 1 space). Two-car-garage units in the same building start at $2,995 (#103, 1,586 sf), over the window.
   - Quality: new construction. MLS lists washer, dryer, refrigerator, gas range, dishwasher, hardwood throughout, double vanity and walk-in closets. The 16 MLS photos show a white quartz waterfall island, light wood flat-panel cabinets, light oak floors, a glass subway-tile shower, a French-door balcony and a modern four-story townhome row. The finishes are newer and lighter than those described on the 4703 Columbia #104 card. The building's Zillow description markets gated entry, a dog park and rooftop terraces with skyline views; a view from #108 is not verified. No on-site gym.
   - Downsides: the Esri aerial (older than the building) shows a truck-trailer yard across Kelly Ave and rail tracks to the south-east, so the block is industrial-edge. Walk Score 60. Only a 1-car garage. Zillow's building page shows a 1,164 sf 2BR at the same $2,395 with no unit number, while the MLS listing says 1,199 sf.
   - Pets: case by case per the listing. Lucy would need an assistance-animal accommodation (not assumed).
   - Walk: Walk Score 60 / Bike 58 / Transit 52 as shown on Estately and Zillow. Straight-line: Oak & Ellum about 1.3 mi, Planet Fitness Columbia Ave about 1.9 mi, Luxx Sports Nutrition about 3.4 mi, Hunger in the Wild about 3.3 mi.
   - Pin: Esri PointAddress for 2080 Kelly Ave (score 100, reverse geocode matches), 32.7708065, -96.7812833.
   - Commute: ~19 min est. from 11.2 mi straight-line (≈1.72 min per straight-line mile, the same ratio as the existing cards). Not a live driving time.
   - Photo: none used (MLS images only); the card links to the Estately listing.
   - Sources: [Estately](https://www.estately.com/listings/info/2080-kelly-avenue-dallas-tx-75215--9), [Coldwell Banker](https://www.coldwellbankerhomes.com/tx/dallas/2080-kelly-ave-108/pid_74109548/), [ByOwner](https://www.byowner.com/rental/houses-apartments-for-rent/skyline-condominiums-2080-kelly-avenue-dallas-tx-75215-578211465), [Zillow building page](https://www.zillow.com/apartments/dallas-tx/skyline-condos/Cq4Zvv/).
   - Reason: a brand-new townhome with an attached garage, in-unit W/D and high-end finishes about 1.5 mi from Downtown, which is the top townhome search area. It is over the baseline and the surroundings are industrial, so treat it as a stretch option.

### Checked and not added (housing)
- **Zang Flats** (1100 N Zang Blvd, 75203; Magnolia Property Co., built 2023–24): the official floor plans show B1 1,171 sf starting at $2,205 and B2 1,277 sf at $2,299. Directory-listed mandatory fees (amenity $15, trash $15, pest $8) bring B1 to about $2,243, over the $2,200 cap. HAR #502 (1,171 sf) is $2,250. TDLR describes one below-grade parking level plus ground-level parking. Not added.
- **Magnolia on Zang Two** (830 N Zang Blvd): the only 2BR (#1303, 1,150 sf) is $2,399. Parking is gated carports. Not added.
- **The Marcus** (2016 S Ervay St #B1, The Cedars, 2025): 1,102 sf at $2,174 plus a $150 mandatory management fee, about $2,324. MLS parking is asphalt/driveway, not a garage. Not added.
- **Interurban Building** (1500 Jackson St): no 2BR available on brightplace or Peek (LB1 #013, 1,196 sf, is marked not available). Garage parking is $105/mo per reviews. Not added.
- **The Merc** (1800 Main St, LyvWell/Brookfield): RentCafe shows no 2BR prices ("Ask for pricing"). It is the same Mercantile Place building as The Element, which was turned down Nov 21 on upkeep, and RentCafe's single review rates it 2.0. Not added.
- **The Drakestone** (former Davis Building, 1309 Main St): the cheapest priced 2BR is B23, 1,321 sf, at $2,872. Over the cap.
- **The Wilson** was turned down on Nov 21 and has not changed: W-0206 is now $1,986–$1,997 total, but there is still no in-unit W/D (directories list community laundry rooms).
- **432 Josephine St** (75246, 1986 townhome, 1,411 sf): $1,995 after a $100 drop. The listing describes controlled-access parking, not a garage, and laminate floors. Not added.
- **2825 Reagan St #D** (75219, 1999, 1,100 sf, $1,750): upstairs unit with 2 carport spaces. Not added.
- Other new HAR rows were 1920s–1980s condos, duplexes and fourplexes with no garage (for example 4620/4624 San Jacinto, 4777 Cedar Springs 4D, Veneto and Tuscany condos in 75206, and the Lochwood fourplexes in 75218). Newer (2015+) townhome rows in the priority ZIPs were all over the ~$2,400 ceiling: 427 W 10th #303 $2,495, 1038 Kings Hwy #1 $2,500, 410 W 9th #201 $2,950, 1626 Andrade Pl $2,600. 4116 Rawlins St (2020) is 1,078 sf. The 10030 Garland Rd rows are Eastlake Residences, already on L2.

### Gyms and supplement stores
No gym or supplement store was added.
- **ViO Performance Collective** (1800 Rock Island St, The Cedars): the official site describes coached strength and conditioning classes in a converted warehouse, with managed hours of Mon–Fri 9–6. It does not list equipment or open-gym access. Not added, on the same standard that kept The Pack Athletic Club off.
- **Vickery Athletics** (4411 Belmont Ave, 75204): a coached class gym. The official page says it has multiple squat rigs, bumper plates, specialty bars and a loading platform, with open gym only after one month of membership. Not comparable to Metroflex, Absolute Recomp or Hunger in the Wild. Not added.
- **East Side Athletic Club** (4003 Commerce St): Yelp marks it closed. Not added.
- Supplements: searches of Dallas County and nearby suburbs turned up only stores already mapped or already reviewed (Bemoxie, 5 Star, Ultimate Sports Nutrition, JSN, Nutrition Nation, Nutrishop Farmers Branch). Nutrishop's official Texas directory lists only Fort Worth and McKinney. Hawk Supplements (Idaho) and DNA Sports Nutrition (California distributor) are online-only for this area.

### Notes
- Dedup: 2080 Kelly Ave was not on any layer (L2, APT, TH, THG, budget, Grapevine) or in any earlier changelog section. Counts: L2 52 (was 51), gyms 96, supplement stores 63.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-26 (America/Chicago) — daily update

Daily pass one day after the Nov 25 update. I looked only for new listings, units and businesses and did not redo earlier rejections except to finish the communities the Nov 25 note left open. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Coppell, Las Colinas, Grapevine and nearby areas. **Plano was excluded.** Townhome search was concentrated on Downtown Dallas, Bishop Arts / North Oak Cliff, and White Rock Lake. Housing rules: 2BR, at least 1,100 sf, a $2,100 baseline and the $2,200 hard cap for apartments and condos, a community parking garage for apartments (a private/attached garage for townhomes), actual unit rows rather than "starting at" prices, and face rent rather than net-effective. Townhomes may sit modestly over $2,200, up to about $2,400, and any overage has to be flagged. Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337. **Nothing was added this pass: no housing card, no gym and no supplement store.** Nothing already on the map was removed or changed. Orange L (L2) stays **51**. Gyms stay **96**. Supplement stores stay **63**.

HAR's site returned a bot-block (HTTP 403) on every rental-search URL tried, so the ZIP-by-ZIP single-unit sweep could not be repeated today. Firecrawl was not available in this environment (the connection requires desktop authentication). Checks below are from official community pages and listing pages retrieved on Nov 26.

### Added
None. Every candidate that met a price or size filter failed the garage rule, the apartment cap, the size rule, or the upkeep/quality screen.

### Checked and not added (housing)
- **Lakeside Lofts** (11500 Lago Vista East, Farmers Branch 75234): official unit rows, Nov 26. The community has a multi-level controlled-access parking garage (official and resident descriptions). Qualifying-size 2BR rows under the cap include B2C 1,307 sf #1240 $1,911 available now, #1158 $2,016, #2311 $1,946 (Dec 19), #1121 $2,119 (Jan 8, 2027) and #2362 $1,949 (Jan 8, 2027); B2D 1,373 sf #1118 $1,947 available now, #1318 $1,929, #1301 $1,974, #1218 $1,979 (Nov 27) and #1432 $2,069 (Nov 30). B2A is 1,106 sf, just over the size line, from $1,743. These are "starting at" rents for the listed unit, and mandatory fees are not itemized on the unit pages (a 2026 resident review describes valet trash near $40/mo). Official finishes: granite, stainless appliances, designer maple cabinets, vinyl or wood-look floors, plush carpet, in-unit W/D. **Not added on upkeep:** brightplace 3.4 overall with building quality 1.9 (200+ reviews). ApartmentRatings is 3.0 (77). Reviews from 2025–2026 describe dirty garages and hallways, inconsistent valet trash, pests, thin walls, and unresolved water leaks and mold. That is the same pattern that kept Mosaic, Camden Farmers Market and Fiori off.
- **Laguna Vista** (1580 Mira Lago Blvd, Farmers Branch 75234): official B1 page, Nov 26. B1 2/2, 1,216 sf: #325 $1,869 available now, #215 $1,999 (Nov 30), #375 $2,056 (Dec 4). Prices are for a 12-month lease. Official special: $1,500 off upfront on a 12-month lease; face rent is used. Official FAQ monthly fees: valet trash $17, pest $3, waste removal $8, plus a $30 one-time parcel-locker fee. A 4-level gated parking garage is listed; the homepage also says free off-street parking and optional garage parking (UMoveFree lists assigned garage parking at $50). All-in for #325 is about $1,897 before an optional garage fee, or about $1,947 with it. **Not added on quality and condition:** the official floor plan lists a black appliance package, a garden tub and washer/dryer connections (in-unit machines are select homes only). ApartmentRatings is 2.9 (64). The newest detailed reviews describe false fire alarms, window leaks, mildew and an uncontrolled garage; a Nov 2024 review is positive. Finishes and the review record are below Maple District Lofts, The Griffin and 4539 Cedar Springs.
- **Mercer Crossing** (11700 Luna Rd, Farmers Branch): official floor plans, Nov 26. B2 1,150–1,164 sf from $1,957; B5 1,297 sf from $2,068; B3 1,238 sf from $2,143; B6 1,318 sf at $2,164. These are plan starts, not unit rows, and the page says additional fees may apply. Official FAQ: reserved detached garages and reserved covered parking, not a community parking garage. Not added. Same parking treatment as Halcyon.
- **The Crosby at the Brickyard** (2001 Wittington Pl, Farmers Branch): official floor plans. Priced 2BR rows at or above 1,100 sf are B4.2 1,230 sf $2,235 and B5.1 1,338 sf from $2,340, both over the apartment cap. B2.2 (1,116 sf) had no price. Not added.
- **Cortland Addison Circle** (15777 Quorum Dr, Addison): official floor plans, prices include mandatory fees. The Ringo 2/2 is 1,035–1,053 sf from $2,159 (under 1,100 sf). The Vista 2/2 is 1,179–1,197 sf from $2,229, available Dec 22, over the $2,200 cap. Spectrum (1,141–1,159 sf) is "contact us," so no price. The community does have a parking garage and select attached garages. No row is both large enough and at or under the cap.
- **The Luxe at Las Colinas** (5000 State Highway 161, Irving): official B2 page. B2 2/2, 1,112 sf, $1,995 on a 12-month term, on the waitlist. The amenity bundle (cable, internet, pest, valet trash, lockers) is $150, so about $2,145 before utilities, still under the cap. Parking on the same page is rentable carports and resident parking, not a community garage. Not added. The plan widget also says "Senior Living: Yes," which was not confirmed as a real restriction.
- **Windsor Addison** (15480 Dallas Pkwy, Dallas 75248, described as Addison): 2BR plans are 989–1,075 sf from $2,174. Under 1,100 sf. Not added.
- **Windsor on White Rock Lake** (9191 Garland Rd): official B1 unit 01325 is 1,070 sf at $2,099 base, available now, on a 15-month term. Required monthly items on that page include an amenity fee $25, pest $4, trash $15 and a utility admin fee $5, about $2,148 before parking. The 1,222 sf B2 plan was unavailable. Private garages are select homes, and the available unit does not say it has one. Not added (under 1,100 sf, and the larger plan is not available).
- **StoneLedge** (401 Boyd Dr, Grapevine): official plans. B2 1,134 sf $2,230 and B3 1,229 sf $2,305, both over the apartment cap. B1 is 1,070 sf with no price shown. Official parking is a permit program: carport $45, detached one-car garage $125, detached two-car $275, attached one-car $165. Not a community parking garage.
- **Terrawood** (3225 Grapevine Mills Blvd N, Grapevine): official leasing page. B2B 1,134 sf from $1,927 and B2C 1,229 sf from $1,920, both advertised on a 22-month term. B2A is 1,073 sf. Official parking is a lot plus private garages and carports, not a community garage. Not added.
- **Vine + Vail** (2311 W Grapevine Mills Cir, Grapevine): the only 2BR on the official homepage is Boulder, 1,075 sf, from $1,919. Under 1,100 sf. The 3BR is 1,712 sf with no price on that page.
- **The Carter** (2149 Anderson Gibson Rd, Grapevine): official unit rows, Nov 26. A podium parking garage is listed, along with breezeway garages, covered parking and private detached garages. Finishes on the plan pages include quartz or white counters, stainless appliances and wood-look floors. Every priced 2BR at or above 1,100 sf is over the cap: B2 1,218 sf #3311 $2,281 available now; B3 1,286 sf #2404 $2,242 and #2218 $2,253 available now; B2.1 from $2,276; B2S #1201 $2,422 (Dec 10). B1 is 1,098 sf and had no price on the index. Not added.
- **Norra** (1801 Summit Ave, Lewisville): official plan ranges, not unit rows. B3 1,169 sf $1,920–$2,535, B5 1,217 sf $1,945–$2,565, B6 1,270 sf $2,030–$2,645. B1 and B2 are 1,056 and 1,085 sf. Official FAQ: detached garages, breezeway garages, carports and open parking, not a community parking garage. Not added.
- **Merit Northern Gateway** (1000 Grandys Ln, Lewisville) and **The Walden** (1910 E SH 121, Lewisville): Apartment Finder shows 2BR "from" about $2,018–$2,028 at Merit and about $2,015–$2,145 at Walden, and lists covered parking. No official unit row at or above 1,100 sf, and no community parking garage, was confirmed. Not added. These two stay open for a later pass if an official unit feed appears.
- **Burnett Lofts at Bishop Ridge** (511 N Ewing Ave, Dallas 75203): official page, Nov 26. Apartments still have unassigned surface parking (already rejected Nov 25). The TH plan is 2/2, 2,154 sf, with a private attached garage, quartz, stainless appliances and a full-size W/D. The page did not display a current TH price. A secondary write-up checked against the site on Oct 1, 2026 listed the townhome from $3,025, which is over the townhome window. Mandatory monthly charges on the official FAQ: pest $10, common-area $10, trash $15, technology $45, cable/internet $70. Not added.
- **Dakota at Bishop Arts** (1836 W Davis St): RentCafe unit rows updated about Nov 25. Dylan 1,127 sf #1216 $1,939 and #1106 $1,999, available now. Presley 1,214 sf #2114 $1,769 available now and #1338 $2,349 (Dec 8). HAR lists private detached garages at $150/mo, and RentCafe lists detached garages and assigned covered parking. Not a community parking garage. Not added.
- Bishop Arts / Oak Cliff townhomes over the window, or without a documented attached garage: **645 N Tyler St #108** (2021, 1,702 sf, attached 2-car garage) $3,200 on HAR. **427 W 10th St #101** $2,500 (ByOwner/NTREIS; over the about-$2,400 townhome ceiling). **629 N Tyler St #108** $2,750. **430 E 8th St #201** $2,950. **381 E Greenbriar Ln #1003** $2,900. **419 W 9th St** $3,800. **2214 Annex Ave #104** (East Dallas, 2023, 1,573 sf, attached 2-car garage) is listed at $3,438, which HAR says is a 12-month proration of $3,750 with one month free. **607 W Page Ave** is $2,200–$2,300 for a renovated half-duplex; the listing text does not document a garage. **605 W Page Ave** is already on the older townhome layer.
- **5451 Ellsworth Ave** (M Streets, 1,221 sf, $2,150 on Zillow as of Nov 21): parking is described as a detached garage with one allotted space, and the listing mentions a vintage-tile bath. Not an attached garage, and the finishes do not match the selected listings.
- Downtown townhome results that named a price were above the window (Marilla, Ross Ave and similar rows from about $2,995). **Reserve at White Rock** and **Eastlake Residences** are already on L2; a Rentler row for Reserve unit 0221 was not added as a second pin.
- **Preston Heights** (6606 Mapleshade Ln, Dallas 75252) was not added. It is far north Dallas on the Plano ISD edge, outside the housing areas for this pass, and Plano housing stays excluded.

### Gyms and supplement stores
No gym or supplement store was added.
- **The Pack Athletic Club** (1350 Manufacturing St #119, Dallas 75207): official site titles it CrossFit and functional group fitness. A schedule page says 24/7 open gym with barbells, racks, rigs and cardio. It is in the same building as Hunger in the Wild, already mapped, and the equipment note does not name a strength floor comparable to Metroflex, Absolute Recomp or Hidden Gym. Not added.
- **Battle Axe Barbell** (1494 W Buckingham Rd, Garland): the official homepage says competition-grade equipment and 24-hour access, and says tours and signups are by appointment, with no set staffed hours. It does not name racks, platforms or bars. Not added. Garland businesses already on the map were left as they are.
- **Oak Cliff Muscle Factory**, **Archon / CrossFit Archon**, **Real Steel Gym** (4570 Brass Way) and **Alpha Strength and Conditioning** (4931 Airline Rd) had no official equipment list I could verify. Not added. **Dallas Barbell**, **Hunger in the Wild**, **Absolute Recomp**, **Hidden Gym** and **Metroflex Plano** are already mapped.
- **Lago Nutrition** (1580 Mira Lago Blvd #113, Farmers Branch): named as first-floor retail on the Laguna Vista site. A Facebook post advertises a protein donut and a tea. The Texas Comptroller record for Lago Nutrition LLC shows the taxpayer account ended Feb 27, 2026, and the SOS file is suspended. No high-stim pre-workout catalog. Not added.
- **Nutrition Source** (3201 S Skyway Cir, Irving): the official catalog is the company's own wellness line (greens, CoQ10, turmeric, joint, sleep). Not a multi-brand high-stim shop. Not added.
- **Nutrishop Farmers Branch** (13150 Senlac Dr): a places listing marks it closed. Not added.
- No new independent store in Grapevine, Coppell, Addison, Irving, Oak Cliff or Las Colinas turned up with a current sourced high-stim pre-workout selection. GNC, Vitamin Shoppe, Luxx, Alpha Fuel, HercSupps and Ultimate Sports Nutrition are already mapped.

### Notes
- Dedup: none of the checked candidates is a new property or unit already missing from L2, APT, TH or THG. Lakeside Lofts, Laguna Vista, Mercer Crossing, Crosby, Windsor Addison, Cortland Addison Circle, Luxe, Terrawood, Stoneledge, Vine + Vail, The Carter, Norra, Merit and Walden were the communities left open on Nov 25.
- Counts unchanged: L2 51, gyms 96, supplement stores 63.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-25 (America/Chicago) — daily update

Daily pass one day after the Nov 24 update. I looked only for new listings, units and businesses and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Coppell, Las Colinas, Grapevine and nearby areas. **Plano was excluded.** This pass repeated the HAR single-unit rental sweep (paged results this time, not just page 1) for 75201–75204, 75206–75208, 75214, 75218, 75219, 75225, 75226, 75230, 75231, 75238, 75243, 75246, 75039, 75038, 75063, 75067, 75057, 75019, 75056, 75001, 75234 and 76051. I also parsed HAR's apartment-community lists by ZIP code to find communities never reviewed in this changelog, and checked their official sites. Bishop Arts / North Oak Cliff got its first full community pass. Housing rules: 2BR, at least 1,100 sf, a $2,100 baseline and the $2,200 hard cap for apartments and condos, a community parking garage for apartments (a private/attached garage for townhomes), actual unit rows rather than "starting at" prices, and face rent rather than net-effective. Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337 using the official galleries. **Two apartment cards were added to the orange L layer. No gym or supplement store was added.** Nothing already on the map was removed or changed.

### Added (orange L)
1. **Echo**: 3083 Herschel Ave, Dallas 75219 (Oak Lawn / Cedar Springs; built 2014, about 200 units)
   - Official floor-plan pages, Nov 25: B1 2/2, 1,125 sf, **#222 $1,889–$2,078**, 2nd floor, standard balcony, "City View", available now. B2 2/2, 1,105 sf, #126 $1,953–$2,148, 1st floor, Juliet balcony, available Dec 1. These are the only 2BR rows. The page shows them as rent for the selected lease term, and no mandatory monthly fee schedule was published on the pages checked. Apartment List labels the same figures "total price" and lists cable as included. Special (Zillow/Apartment List): $500 move-in special on select homes; unit eligibility is not stated. January 2027 start is **not confirmed**.
   - Parking type: community parking garage. The official amenities list two-story underground parking with controlled access. Rent.com says residents may reserve up to 2 spaces per home at $25/mo per space. Whether unreserved garage parking is free was not confirmed.
   - Quality: Signature (black GE appliances, granite, dark gray cabinets) or Premium (stainless, quartz, white subway tile) interiors; which package each unit has is not stated. The official gallery (undated) shows espresso cabinets, granite or quartz, stained-concrete floors, a courtyard pool and a sky lounge with a skyline view. It has a 9-ft ceiling, walk-in closets, in-unit W/D, a multi-level fitness center, a clubhouse and EV charging.
   - Pets: max 2; $200 fee, $200 deposit and $25/mo per pet; breed list; no weight limit stated. Lucy would need an assistance-animal accommodation (not assumed).
   - Walk: Walk Score 79 / Transit 52 / Bike 67 as shown on Zillow. Straight-line: Vitamin Shoppe Lemmon Ave about 0.4 mi (chain), Equinox about 0.8 mi, Hunger in the Wild about 1.4 mi.
   - Pin: Esri PointAddress for 3083 Herschel Ave (score 100), 32.8148563, -96.8169686. On the Esri aerial the point sits on the courtyard building at Cedar Springs/Herschel.
   - Commute: ~13 min est. from 7.8 mi straight-line (≈1.72 min per straight-line mile, the same ratio as the existing cards). Not a live driving time.
   - Photo: official gallery kitchen photo (community, not unit #222).
   - Sources: [official floor plans](https://www.echodallas.com/floorplans), [B1](https://www.echodallas.com/floorplans/b1), [B2](https://www.echodallas.com/floorplans/b2), [amenities and pet policy](https://www.echodallas.com/amenities), [gallery](https://www.echodallas.com/photogallery), [Zillow](https://www.zillow.com/b/echo-apartments-dallas-tx-5jChcR/), [Apartment List](https://www.apartmentlist.com/tx/dallas/echo), [HAR](https://www.har.com/echo/apartment_5268A).
   - Reason: a 1,125 sf city-view 2BR at $1,889 in walkable Oak Lawn with an underground garage. That is well under the baseline, and the finishes are in line with 4539 Cedar Springs next door. Downsides: mandatory fees are unpublished, only two 2BR units are listed, and January timing is unconfirmed.
2. **The Lucas**: 2924 Lucas Dr, Dallas 75219 (Oak Lawn, beside the Dallas North Tollway; built 2016, 387 units)
   - Official site floor-plan widget (the property inventory feed on thelucasapartments.com), Nov 25. 2BR rows at or above 1,100 sf: B1.2 1,143 sf **#1034 $1,772 (Jan 23, 2027)** and #2034 $1,731 (Dec 29). B1 1,119 sf **#1013 $1,801 (Jan 4, 2027)**, #4024 $1,822 (Jan 30, 2027), #2014 $1,788 (now), #3093 $1,862, #4014 $1,836 and #4068 $1,846 (December). B2 1,155 sf #3109 $1,812 (Dec 1). B5 1,298 sf #3041 $1,917 (Dec 1) and #2041 $1,975 (Dec 29). These are base rents, and the lease term is not shown. PadMapper says no required monthly charges are confirmed, so fees are unknown. January 2027 availability is **confirmed** for #1013, #1034 and #4024. Official special: up to 6 weeks free on a 12+ month lease, restrictions apply. Face rent is used.
   - Parking type: community parking garage. The official FAQ lists a parking garage and private garages; the amenities list off-street, carport and garage options. The Esri aerial at the address point shows a multi-level parking deck with cars on the roof level, wrapped by the building. Garage fees are not published.
   - Quality: granite, stainless appliances, wood-look plank floors, pantry shelving, built-in closet systems, spa showers and full-size W/D. The official gallery includes photos of unit 3086 (undated): espresso cabinets, light granite island, stainless appliances and tiled walk-in showers. There are two pools, a cabana, a fitness studio with a spin/yoga room, a coworking lounge and a skyline terrace. No view is stated for the listed units.
   - Pets (PadMapper, property-supplied): up to 3; $400 fee and $50/mo per pet; dog breed list. Lucy would need an assistance-animal accommodation (not assumed).
   - Walk: the Walk Score for this address was not verified. Echo, about 0.1 mi east, shows 79; that score is not carried over. Straight-line: Vitamin Shoppe Lemmon Ave about 0.5 mi, Equinox about 0.9 mi, Hunger in the Wild about 1.3 mi.
   - Pin: Esri PointAddress for 2924 Lucas Dr (score 100), 32.814787, -96.8185912, on the building with the wrapped parking deck.
   - Commute: ~13 min est. from 7.7 mi straight-line (same 1.72 ratio). Not a live driving time.
   - Photo: official gallery kitchen photo labeled unit 3086 (not a listed unit).
   - Sources: [official floor plans](https://www.thelucasapartments.com/apartments/tx/dallas/floor-plans), [FAQ](https://www.thelucasapartments.com/apartments/tx/dallas/faq), [amenities](https://www.thelucasapartments.com/apartments/tx/dallas/amenities), [gallery](https://www.thelucasapartments.com/apartments/tx/dallas/photo-gallery), [PadMapper](https://www.padmapper.com/buildings/p173051/the-lucas-apartments-at-2924-lucas-dr-dallas-tx-75219).
   - Reason: several 1,119–1,298 sf 2BR units at $1,731–$1,975 with a structured garage, three of them with confirmed January 2027 dates. That is the strongest January fit on the map at this price. The finishes match the selected-listing standard. Downsides: fees, garage pricing and Walk Score are unverified.

### Checked and not added (housing)
- **5960 Lost Valley Dr, The Colony** (rejected Nov 23 as under-documented): the price dropped to $1,995 (from $2,150) on Nov 24; it has an attached 2-car garage and is 2009, 2/2.5, 1,323 sf. Still not added: HAR shows a single photo, and the same community's 5980 Stone Mountain Rd was below the quality bar.
- **529 Ranch Trl #152, Irving** (Villas at Valley Ranch; 1985, 2/2, 1,302 sf, $2,100, just listed): MLS parking is "additional, common", with no garage documented.
- **270 Legends Dr, Lewisville** (2005 townhome, 2-car attached garage, $2,400): status is Under Contract (pending).
- **9820 Smokefeather Ln, Dallas 75243** ($2,300): 2 carport spaces, no garage. **2933 Shelby Ave, 75219** (1973 condo, 1-car garage): $2,300, over the condo cap. **5740 Martel Ave B2, 75206** (1983, 1,106 sf, $1,725): only a covered spot is documented (remarks), and the finishes are older.
- Bishop Arts / Oak Cliff: **Bishop North** (underground garage) 2BR $2,799+; **Bishop Canopy** $2,814+; **Vance at Bishop Union** (formerly Novel Bishop Arts, garage) 2BR ≥1,110 sf from $2,378–$2,463 face (4 weeks free advertised); **Seale 707** Gardenia 2BR $2,360; **LTD West Commerce** (enclosed garage) has only B1 1,074 sf rows available ($1,905.50 total), and its ≥1,100 sf plans are "call"; **The Caroline** (2026) 2BR ≥1,100 sf from $2,329 total; **Burnett Lofts** has surface parking only for apartments.
- **The Gentry on M Streets** 2BR $2,675. **555 Ross** B3 1,233 sf about $2,224+ plus $60 garage. **Atelier** 2BR $3,645+. **Trinity Loft** Flat 1 1,226 sf "starting at $2,150" with no unit rows or Flat 1 parking terms (only Flat 2 lists an attached garage, $2,465). **The Hayden** (White Rock) townhomes with garages $3,100+.
- **Avery on Southwestern** and **Live Oak at the Branch**: garden-style with detached/attached garages for rent ($100–$165/mo), not a community parking garage (same treatment as Halcyon on Nov 13).
- HAR community lists also surfaced suburban communities not yet reviewed (Mercer Crossing, Laguna Vista, Lakeside Lofts and Crosby at the Brickyard in Farmers Branch; Windsor Addison; Cortland Addison Circle; Luxe at Las Colinas; Grapevine's Terrawood, Stoneledge, Carter and Vine and Vail; Lewisville's Norra, Merit and Walden). They were not checked today and remain open for a later pass.

### Gyms and supplement stores
No gym or supplement store was added this pass.
- **Fit Core Supplements** (The Colony, already mapped), recheck only, no change: the Exa Places record now shows **Status: Open**, with Wed–Sat 12–7 PM and Sun 12–6 PM, closed Mon–Tue. The newest reviews it shows are from 2024. The listed website (a Clover online-ordering page) returned an empty page, and The Colony Chamber listing still shows the address. Operating status is likely open but not confirmed from an official page.
- **The Barbell Club** (3112 Swiss Ave, 75204): the official site describes small-group classes capped at 12 and private training, not an open gym.
- **Cowboys Fit Downtown** (1500 Jackson St #120): a multi-location premium club (turf, recovery lounge, classes). No strength-equipment evidence beyond "equipment used by the Dallas Cowboys". Not added.
- **Compendi Strength & Conditioning** (3821 Ross Ave): Exa Places marks it closed. **Alpha Royal** (Harry Hines) sells enhancement honey products, not sports supplements.
- Irving/Las Colinas supplement-store results were chains, CBD shops, wellness offices or a closed herb shop. No new independent store with sourced high-stim pre-workout stock turned up.

### Notes
- Dedup: Echo and The Lucas were not on any layer (L2, APT, TH, THG, budget, Grapevine) and do not appear in any earlier changelog entry. 4539 Cedar Springs (about 0.15–0.2 mi away) is a separate building.
- Orange L (L2) is now **51** listings (was 49).
- HAR rental searches worked by curl with pagination until HAR's bot protection returned 403 on a burst of parallel community-list requests; after that I fetched one page at a time. Apartments.com and Zillow returned 403/denied in the browser; Rent.com returned 429.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-24 (America/Chicago) — Plano housing removed

Trentin said Plano is too far out. All housing listings located in Plano were removed from the map. Gyms, supplement stores, and other non-housing pins in Plano were left unchanged. **Plano is excluded from the housing search going forward** — do not add Plano apartments, condos, or townhomes. Other mapped areas are unchanged.

Orange L (L2) is now **49** listings (was 61). The townhomes-with-garage layer (THG) is now **17** (was 21).

### Removed (orange L, 12)
1. **8729 Manhattan Ave** — 8729 Manhattan Ave, Plano 75024 (Hidden Creek Estates townhome; added 2026-11-24, commit bff7188)
2. **Legacy North** — 5765 Bozeman Dr, Plano 75024
3. **MAA Legacy** — 5741 Martin Rd, Plano 75024
4. **Windsor Metro West (borderline)** — 8055 Windrose Ave, Plano 75024
5. **Link at Plano** — 1045 15th Pl, Plano 75074
6. **Windsor Preston** — 7950 Preston Road, Plano 75024
7. **Cortland West Plano** — 8205 Towne Main Drive, Plano 75024
8. **Legacy Village Apartment Homes** — 7001 Parkwood Boulevard, Plano 75024
9. **Camden Legacy Park** — 6600 Preston Road, Plano 75024
10. **Villas at Legacy** — 5301 West Spring Creek Parkway, Plano 75024
11. **Creekside at Legacy** — 6300 Windcrest Drive, Plano 75024
12. **Windsor West Plano** — 2100 Legacy Drive, Plano 75023

### Removed (townhomes with garage / THG, 4)
1. **4535 Woodsboro Ln** — 4535 Woodsboro Ln, Plano, TX 75024
2. **8745 Manhattan Ave** — 8745 Manhattan Ave, Plano, TX 75024
3. **8609 Heather Ridge Dr** — 8609 Heather Ridge Dr, Plano, TX 75024
4. **8734 Manhattan Ave** — 8734 Manhattan Ave, Plano, TX 75024

## 2026-11-24 (America/Chicago) — daily update

Daily pass one day after the Nov 23 update. I looked only for new listings, units and businesses, and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Plano, Coppell, Las Colinas (including the Mandalay Canal / Lake Carolyn), Grapevine and nearby areas. This pass repeated the HAR single-unit rental sweep by ZIP code for 75204, 75206, 75214, 75219, 75226, 75201, 75039, 75067, 75019, 75056 and 75001, and added ZIP codes not covered on Nov 23: 75024 and 75093 (Plano), 75063 and 75038 (Irving, around Las Colinas) and 76051 (Grapevine). It also ran a new-construction/lease-up search and searched for gyms and supplement stores across the full scope. Housing rules: 2BR, at least 1,100 sf, a $2,100 baseline and the $2,200 all-in hard cap for apartments and condos (garage charges count), and a community parking garage, or a private/attached garage for a townhome, with townhomes listed only up to about $2,400. Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337 using the full MLS photo sets. **Two townhome cards were added to the orange L layer. No gym or supplement store was added.** Nothing already on the map was removed or changed.

### Added (orange L)
1. **8729 Manhattan Ave**: Plano 75024 (Hidden Creek Estates, a west Plano townhome community in Frisco ISD; built 2006)
   - MLS 21440417, For Rent Active and shown as just listed on HAR on Nov 24 (listing updated Nov 20). **$2,300/mo** for a 2BR/2.5BA, 1,632 sf, two-story townhome with an upstairs game room. Estately, Rent.com and Texas Pride Realty show the same price. HAR lease terms: deposit $2,300, $50 application fee, lease 1 year plus. Tenant pays all utilities (NTREIS via Texas Pride Realty). No HOA amount or other monthly fee is listed, and no source says the tenant pays the HOA. No special.
   - Availability: Roots shows it available Nov 19, 2026, so it is available now; a January 2027 start is **not confirmed**.
   - Parking type: private attached garage. HAR: Garages 2 / Attached, 20 x 20, faces front, single door. The MLS photos show the 2-car front garage; the garage-interior photo shows shelving and stored items.
   - Quality: the listing says brand-new flooring with no carpet and fresh paint. The 26 MLS photos show white cabinets, granite counters and island, a black range, wood-look plank floors on both levels, a frameless glass shower, and a fenced patio backing onto a lawn and paved trail. That is better than the other Hidden Creek rows checked today (below). HAR lists a refrigerator, dishwasher and disposal but no washer/dryer (hookups shown). Photo dates are not stated. No view or balcony is listed.
   - Pets: HAR lists breed restrictions, a number limit and a size limit (cats and dogs OK). Lucy would need an assistance-animal accommodation.
   - Walk: Walk Score 18 / Transit 0 as shown on Estately, so it is car-dependent. Straight-line distances: Absolute Recomp Frisco about 1.1 mi, Harter Strength and Conditioning about 1.2 mi, Total Nutrition Plano about 1.3 mi and Ultimate Sports Nutrition Frisco about 1.4 mi (all already on the map).
   - Pin: Esri PointAddress for 8729 Manhattan Ave (score 100), 33.0973231, -96.7845922. The Nominatim forward geocode resolves to OSM way/252516501 (house 8729), about 45 m away.
   - Commute: ~31 min est. from 18.0 mi straight-line (≈1.72 min per straight-line mile, the same ratio as the existing cards). Not a live driving time.
   - Photo: none used, because the only images are MLS photos. The card links to the HAR listing (`linkType: listing`).
   - Sources: [HAR](https://www.har.com/homedetail/8729-manhattan-ave-plano-tx-75024/1145688), [Estately](https://www.estately.com/listings/info/8729-manhattan-avenue-plano-tx-75024), [Rent.com](https://www.rent.com/r/8729-manhattan-ave-plano-tx-31718407), [Texas Pride Realty](https://www.texaspriderealty.com/property/21440417/).
   - Reason: a freshly updated 1,632 sf 2BR plus game-room townhome with an attached 2-car garage at $2,300, inside the ~$2,400 townhome window. It is close to mapped strength gyms and independent supplement shops in west Plano / Frisco. The downsides are car dependence and a long commute estimate to Tower 909.
2. **2525 Champagne Dr**: Irving 75038 (Villas of Cottonwood Creek, about 2.7 mi west of Tower 909; built 2002)
   - MLS 21416132, active on HAR's 75038 rental search and on Estately (35 days on site, last updated Oct 20) and PadMapper, Nov 24. **$2,400/mo** for a 2BR/2.5BA, 1,528 sf, two-story townhome with a loft. That is at the ~$2,400 townhome ceiling. Tenant pays all utilities (NTREIS via Texas Pride Realty). The current deposit, lease term, HOA payer and any monthly fees are not published, and PadMapper says fee information is incomplete. The unit's 2025 lease listing (MLS 20963615, Coldwell Banker) showed a $2,400 deposit and $500 pet deposit; current terms may differ.
   - Availability: no move-in date is stated (PadMapper shows "—"), so January 2027 is **unknown**.
   - Parking type: private attached garage. The listing remarks say attached 2-car garage. NTREIS via Texas Pride Realty lists 2 garage spaces and a door opener, and an MLS photo shows the garage interior.
   - Quality: the 14 MLS phone photos show white shaker cabinets, granite, a stainless refrigerator, range and microwave, tile and wood-look floors downstairs, carpet in the bedrooms, a front-load washer and dryer, and a smart thermostat. This unit is updated compared with 2521 Rue De Ville in the same enclave (below). The photo set is small and lower-resolution, and photo dates are not stated. No view or balcony is listed.
   - Pets: the current listing does not state a policy. The 2025 listing allowed pets with a $500 pet deposit. Lucy would need an assistance-animal accommodation.
   - Walk: Walk Score 42 / Bike 34 / Transit 26 as shown on Estately. Absolute Recomp Las Colinas is about 3.9 mi straight-line and GNC Las Colinas about 1.4 mi. No independent supplement store on the map is within 5 mi.
   - Pin: Esri PointAddress for 2525 Champagne Dr (score 100), 32.8651676, -96.9815683. The Nominatim forward geocode resolves to OSM way/9996636 (house 2525), about 19 m away.
   - Commute: ~5 min est. from 2.7 mi straight-line (same 1.72 ratio). Not a live driving time.
   - Photo: none used, because the only images are MLS photos. The card links to the Estately listing (`linkType: listing`).
   - Sources: [Estately](https://www.estately.com/listings/info/2525-champagne-drive-irving-tx-75038--1), [PadMapper](https://www.padmapper.com/rentals/12885482p/2-bedroom-2-bath-apartment-at-2525-champagne-dr-irving-tx-75038), [Texas Pride Realty](https://www.texaspriderealty.com/property/21416132/), [Coldwell Banker 2025 lease record](https://www.coldwellbankerhomes.com/tx/irving/2525-champagne-dr/pid_65762529/).
   - Reason: the closest qualifying housing to Tower 909 on the map, at about 2.7 mi straight-line. It is a 1,528 sf 2BR plus loft townhome with an attached 2-car garage, an updated white/granite/stainless kitchen and in-unit W/D. Downsides: it is at the top of the townhome window, the fees, pet terms and availability are unpublished, and the photo set is thin.

### Checked and not added (housing)
- **4516 Sycamore Dr, Plano** (Hidden Creek Estates Ph 2; 2004, 2/2.5 + game room, 1,597 sf, 2-car garage, $2,195, MLS 21379556, listed Nov 19 with a discount for move-in before Dec 20): not added on quality. The 40 MLS photos show the original honey-maple cabinets, laminate counters and white appliances, below the selected-listing bar.
- **4645 Penelope Ln, Plano** (Hidden Creek; 2007, 2/2.5, 1,398 sf, attached 2-car garage, $2,195 plus a mandatory $49.95/mo resident benefits package, about $2,245; W/D and fridge included; MLS 21348263): not added. It has been on the market since August (available Aug 3), and the photos show wood-tone cabinets, laminate counters and carpet upstairs.
- **2521 Rue De Ville, Irving** (Villas of Cottonwood Creek; 2000, 2/2.5, 1,412 sf, attached 2-car garage, $2,350, W/D and fridge included, available Nov 18; MLS 21403136): not added on quality. The photos (staged, undated) show honey-maple cabinets and black appliances, the same dated builder-grade pattern that kept 5980 Stone Mountain Rd off on Nov 23.
- **2464 Southcourt Cir, Irving** (Lakeside Landing, gated; 1997, 2/2.5, 1,230 sf, $2,100, MLS 21428158): not added. Estately/NTREIS show an **HOA of $300/mo** with no statement of who pays it, so it could be about $2,400. The garage is listed only as "2 garage spaces / driveway". The photos show dark tile, brown walls and dated baths, and a Zumper copy of an older listing says there is no dishwasher.
- **3131 Wycliff Ave, Dallas 75219** (Oak Lawn; 1974, 2/2, 1,445 sf, own 1-car garage plus an assigned space, $2,250, Walk Score 91): not added. Estately classifies it as a condo, so the $2,200 apartment/condo cap applies. The $570/mo HOA payer is not stated.
- **East Village II, 4315 Scurry St, Dallas 75204** (2026 townhomes with attached 2-car garages): Unit 105 (2/2.5, 1,548 sf) is $3,150 per Rentler/Rent Duck, over the window.
- Other HAR rows: **4203 Holland Ave #10** (1985, 2/2.5, 1,131 sf) is $2,500, over the window. In Lewisville, **217 / 241 Barrington Ln** ($2,250 / $2,350) and **2500 Rockbrook Dr 2A-16 / #40** ($2,250 / $2,395) are 3BR townhomes, outside the 2BR spec and noted only as leads. **6201 Chapel Hill Blvd** (Plano, 3BR at $2,394–$2,419) and **3833 Marcillia Cir** (Irving, 3BR at $2,400) were also not evaluated as 2BR. **449 Harris St** (Coppell, 1985 Windance condos at $1,975–$2,000), **2524 Preston Rd #206** (Plano, 1995 condo) and the 75206 / 75214 / 75219 rows at $1,700–$2,450 (1920s–1980s condos and duplexes) have no documented garage. **2175 Tucker St #2102** is a unit at Magnolia at Lakewood, already on L2. Addison 75001, Grapevine 76051 and Downtown 75201 had nothing qualifying.
- The lease-up search found only already-rejected properties (Indie Deep Ellum, Oak & Ellum, already mapped) and The Alton Oak Lawn (2BR from $3,130).

### Gyms and supplement stores
No gym or supplement store was added this pass.
- **Nutrition Nation** now has an official site and a locations page (Arlington x2, Westworth Village, Bedford at 3302 Harwood Rd, Mesquite and Fort Worth). The Carrollton store rejected earlier is no longer listed. Not added: the site features its house brand (Inroads Nutrition) and has no multi-brand high-stim catalog, and Bedford is outside the listed scope cities.
- **D1 Performance and Nutrition** (2914 Brown Trail, Bedford): the official catalog is mostly wellness/MLM lines (Arbonne, IDLife, AdvoCare, FitAid), with one pre-workout. It does not meet the high-stim standard.
- **Iron Den** (Flower Mound): the official site describes a 5,000 sf personal-training facility with limited open gym ($100/mo) and gives no equipment list beyond a "Lou Ferrigno's personal equipment" claim. Not added.
- **Get Yok'd Nutrition** has a strong high-stim catalog, but its official store pages are all in California.
- A Carrollton supplement-store directory search returned only GNC, Herbalife clubs and MLM resellers. Plano/Lewisville searches returned only already-mapped stores (Alpha Fuel, HercSupps).
- Flag only, no change made: an Exa Places listing describes **Fit Core Supplements** (The Colony, already mapped) as "closed" while still listing Wed–Sun hours. This should be rechecked; its operating status was not verified today.

### Notes
- Dedup: 8729 Manhattan Ave and 2525 Champagne Dr were not on any layer (L2, APT, TH, THG, budget, Grapevine). The THG layer already has four other Hidden Creek units (8734 and 8745 Manhattan Ave, 4535 Woodsboro Ln, 8609 Heather Ridge Dr), and 8729 is a separate unit. The nearest THG cards to 2525 Champagne are the Las Brisas condos at 4236 Cuesta Dr and 2625 Encina Dr #4, a different community. Counts: L2 59 → 61. Gyms (96) and supplement stores (63) are unchanged. housing-photos.js entries: 119 → 121 (link-only cards).
- HAR search filters in the URL were ignored by HAR; I parsed the first page (up to 120 rows) of each ZIP's rental results myself, so very large ZIPs (75204, 75206, 75219) were only partly covered. Apartments.com was not used.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-23 (America/Chicago) — daily update

Daily pass one day after the Nov 22 update. I looked only for new listings, units and businesses, and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Plano, Coppell, Las Colinas (including the Mandalay Canal / Lake Carolyn) and nearby areas. Earlier passes had not covered single-unit townhome rentals by ZIP code, so this pass ran filtered HAR rental searches (2BR+, $1,800–$2,450) for 75204, 75206, 75214, 75226, 75201, 75039, 75019, 75056, 75067 and 75001. It also covered the UDR Vitruvian Park portfolio (Fiori), Las Colinas / Lake Carolyn (Olympus), Lewisville Old Town / Castle Hills, and a Greystar/Lincoln/Bell sweep of Uptown and Oak Lawn. Housing rules: 2BR, at least 1,100 sf, a $2,100 baseline and the $2,200 all-in hard cap for apartments (garage charges count), and a community parking garage, or a private/attached garage for a townhome, with townhomes listed only up to about $2,400. Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337. **Two townhome cards were added to the orange L layer. No gym or supplement store was added.** Nothing already on the map was removed or changed.

### Added (orange L)
1. **4703 Columbia Ave #104**: Dallas 75226 (Old East Dallas / Peak's Suburban Addition, between Deep Ellum/Baylor and Lakewood; Las Palmas of Dallas condo regime; built 2018)
   - HAR, MLS 21396897, For Rent Active on Nov 23 (listed Sep 26). **$2,200/mo** for a 2BR/2.5BA, 1,644 sf, three-story townhome. eXp, Estately, PadMapper and @properties show the same price. The landlord pays water (listing remarks). No community fees are listed. Deposit $2,200, $50 application fee per adult, lease 1 year plus. No special.
   - Availability: no move-in date is stated (PadMapper shows "—"), so January 2027 is **unknown**.
   - Parking type: private attached garage. HAR: Garages 2 / Attached, 20 x 19, epoxy floor, door opener, faces front. Corner lot.
   - Quality: the 17 MLS photos show white shaker cabinets, granite counters and island, stainless range, microwave and dishwasher, wood-look floors and tiled showers. They look like new-construction staging and their date is not stated. Each bedroom has its own full bath, and there is a first-floor office. The MLS lists no refrigerator or washer/dryer: the fridge alcove is empty and the photos show W/D hookups. No view or balcony is listed.
   - Pets: MLS lists breed restrictions, a size limit and cats OK; remarks say case by case. Lucy would need an assistance-animal accommodation.
   - Walk: Walk Score 74 / Bike 79 / Transit 53 as shown on Estately. Planet Fitness Columbia Ave, already on the gym layer, is about 0.1 mi away straight-line.
   - Pin: Esri PointAddress for 4703 Columbia Ave (score 100), 32.7938346, -96.7658713. OSM has 4703 only as an address interpolation, not a building. Nominatim reverse-geocodes the pin to the adjacent footprint tagged 4709 Columbia Ave (OSM way/711067099, about 20 m away) and gives ZIP 75246; the listing uses 75226. Which building in the complex is #104 is not identified.
   - Commute: ~19 min est. from 11.1 mi straight-line (≈1.72 min per straight-line mile, the same ratio as the existing cards). Not a live driving time.
   - Photo: none used, because the only images are MLS photos. The card links to the HAR listing (`linkType: listing`).
   - Sources: [HAR](https://www.har.com/homedetail/4703-columbia-ave-104-dallas-tx-75226/15071538), [Estately](https://www.estately.com/listings/info/4703-columbia-avenue-dallas-tx-75226), [eXp](https://www.exprealty.com/dallas-tx-real-estate/las-palmas-of-dallas/104-4703-columbia-ave), [@properties](https://www.atproperties.com/21396897/4703-columbia-avenue-104-dallas-texas-75226-ntreis), [PadMapper](https://www.padmapper.com/rentals/27828736p/2-bedroom-2-bath-apartment-at-4703-columbia-ave-dallas-tx-75226).
   - Reason: a 2018, 1,644 sf 2BR townhome with an attached 2-car garage at $2,200 (water included). That is under even the apartment cap. It has current-looking finishes comparable to 4539 Cedar Springs and 2403 N Washington, and it sits in Old East Dallas, near the selected Elysian Heights / Ross Ave area.
2. **130 Barrington Ln**: Lewisville 75067 (Continental Square, a gated townhome enclave near I-35E and SH 121; built 2007)
   - MLS 21414644, active on HAR's 75067 rental search and on Estately, BHHS, eXp and Zillow, Nov 23 (listed Oct 17). **$2,295/mo** for a 2BR/2.5BA, 1,838 sf, two-story corner townhome with an upstairs game room that can serve as a third bedroom or office. Estately and BHHS show an HOA of $145/mo (Principal Mgmt Group of N Texas). No source says who pays it, so confirm it is the owner's.
   - Zillow listing terms: lease of 12 months or more, credit 680+, income 4x rent, tenant pays utilities and renter's insurance, no washer/dryer and no refrigerator provided.
   - Availability: MLS date available is 10/19/2026 (BHHS), so it is available now; a January 2027 start is **not confirmed**. Zillow history shows it listed at $2,395 in Sep 2025, then $2,295.
   - Parking type: private attached 2-car garage. MLS via BHHS: 2 garage spaces, attached, faces front, plus a driveway.
   - Quality: MLS lists granite counters, an eat-in kitchen, a pantry, electric range, dishwasher and disposal. The 26 photos show cherry-tone cabinets, a stainless range and microwave, wood-look floors, soaring family-room ceilings, a covered patio and a fenced yard. The photos show winter landscaping and their date is not stated. The finishes are 2007-era but clean. No view or balcony is listed.
   - Pets: case by case; Zillow terms say one small pet or no pet. Lucy would need an assistance-animal accommodation, under which size limits and pet fees should not apply.
   - Walk: Walk Score 64 / Bike 48 as shown on Estately. Absolute Recomp Lewisville is about 1.3 mi and Alpha Fuel Nutrition about 2.9 mi straight-line (both already on the map).
   - Pin: Esri PointAddress (score 100), 33.0170592, -96.993876. The Nominatim forward geocode of 130 Barrington Ln resolves to OSM building way/351473088, about 10 m away. That building's reverse geocode gives its other address, 132 Barrington Ln.
   - Commute: ~19 min est. from 10.8 mi straight-line (same 1.72 ratio). Not a live driving time.
   - Photo: none used, because the only images are MLS photos. The card links to the Estately listing (`linkType: listing`).
   - Sources: [Estately](https://www.estately.com/listings/info/130-barrington-lane-lewisville-tx-75067), [BHHS](https://global.bhhs.com/rentals/130-Barrington-Lane-Lewisville-TX-75067-440610864), [Zillow](https://www.zillow.com/homedetails/130-Barrington-Ln-Lewisville-TX-75067/113226287_zpid/), [eXp](https://www.exprealty.com/lewisville-tx-real-estate/the-twnhms-at-continental-s/130-barrington-ln).
   - Reason: a 1,838 sf 2BR plus flex-room townhome with an attached 2-car garage at $2,295, inside the ~$2,400 townhome window. It is in a gated community in Lewisville (in scope), about 1.3 mi from a mapped strength gym. Downsides: you would supply the fridge and W/D, and the HOA payer needs confirming.

### Checked and not added (housing)
- **Fiori on Vitruvian Park** (UDR, 3990 Vitruvian Way, Addison): official UDR unit feed, Nov 23. B2C #402, 1,135 sf, is $1,977 for a 12–14-month term, available Jan 23, 2027. The official parking page lists "Parking Garage $50/month (Required)" and the official technology rent is $70. brightplace lists trash $27, pest $3, package lockers $10 and an unlabeled $6.95. That comes to about $2,144 all-in (about $2,189 if the $44.99 DIRECTV item is mandatory, which is unconfirmed), and there is an official "$1,750 off January 2027" special if you move in by Nov 30. It passes price, size and garage. **Not added on upkeep:** brightplace 3.4 overall with building quality 2.4, and reviews cite elevator outages lasting months, water intrusion/mold and pests. That is the same pattern that kept Mosaic and Camden Farmers Market off on Nov 22. The other 2BR rows are 1,036 sf or $2,262+.
- **Olympus Las Colinas** (692 Lake Carolyn Pkwy; Nov 7 rejection reopened only because the price dropped): official B2A #105W, 1,175 sf, is now $2,081 (available now) and #341E is $2,166 (Jan 24, 2027). It has a multi-level gated garage. Not added: mandatory monthly fees are still not published (RentCafe lists pet fees only, and reviews mention mandatory package/trash/pest charges), so it cannot be shown to stay under $2,200 with only $119 of headroom. brightplace building quality is 3.1, with pest, elevator and roof-leak reports. Walk Score 42 (Zillow).
- **5980 Stone Mountain Rd, The Colony** (Cascades at the Legends; 2009, 2/2.5, 1,323 sf, attached garage, $2,195, available immediately; MLS 21399562): not added. The finishes are dated builder-grade (wood-tone cabinets, black appliances), it is car-dependent (Walk Score 29 on Estately), and it falls below the selected-listing quality bar. **5960 Lost Valley Dr** in the same community ($2,150) has a single listing photo, which is under-documented.
- **2925 Saint Andrews Dr, Lewisville** (Enclaves at Silver Creek; 2004, 2/2.5, 1,544 sf, attached garage): $2,395 plus a $40/mo resident-benefit fee is about $2,435, over the ~$2,400 townhome window.
- **1626 Andrade Pl, Dallas 75204** (2024 townhome, 2/2.5, 1,425 sf): $2,600, over the window.
- HAR 75206 / 75214 / 75219 / 75204 2BR rentals at $1,800–$2,450 were mostly 1920s–1980s condos and duplexes with no garage. **6159 Oram St #203** (2007 condo, 1,153 sf, $2,395) has no documented community garage. **3904 Rawlins St #110** (1981, $2,150) and **3919 Cole Ave #105** (1981, $2,350) have no documented garage and older finishes. Coppell 75019 rows were 1980s condos and houses. Addison 75001 and Downtown 75201 had no rental in range. Las Colinas 75039 had only a 1-bath Grand Treviso condo.
- Brightplace sweeps of Addison (Addison Grove 2BR $2,514 plus a $150 garage fee), Lower Greenville (Alexan Lower Greenville $3,071+), State Thomas (Ravello $2,712) and Henderson (The Bowen 2BR $2,685+; Camden Henderson $2,479+) found nothing under the caps. Cortland at Castle Hills 2BR rows are $2,185–$2,370 base with brightplace 2.5 (already rejected Nov 14). Ellis at Old Town's SB1 is $2,273 total.
- Apartments.com timed out or returned 403 again. HAR rental searches worked through the fetch tool.

### Gyms and supplement stores
No gym or supplement store was added this pass.
- **Cratos Fitness** (Plano): thecratosfitness.com still serves only a JavaScript redirect to "/lander", so its operating status is still unverified.
- **EōS Fitness Addison** (3854 Belt Line Rd): EōS's own page still says "Coming Soon", so it is not open and was not added.
- **Supplement Superstores** carries a broad pre-workout catalog, but its official store list covers only Missouri, Illinois, Kansas, Oklahoma and Indiana, with no Texas stores. Searches for new independent supplement shops in Irving, Coppell, Addison, Lewisville and Dallas returned only already-mapped shops (HercSupps, Alpha Fuel) or chains.

### Notes
- Dedup: 4703 Columbia Ave and 130 Barrington Ln were not on any layer (L2, APT, TH, THG, budget, Grapevine), and none of the checked candidates was already mapped. Counts: L2 57 → 59. Gyms (96) and supplement stores (63) are unchanged. housing-photos.js entries: 117 → 119 (link-only cards).
- Validation: all inline scripts pass `node --check`; housing-photos.js loads; the page loads in headless Chrome with L2 = 59 and both new cards present. The only 404s are a Leaflet layers.png and favicon.ico, which are not part of this change.
- No property, landlord, agent, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-22 (America/Chicago) — daily update

Daily pass one day after the Nov 21 update. I looked only for new listings, units and businesses, and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Plano, Coppell, Las Colinas (including the Mandalay Canal / Lake Carolyn) and nearby areas. This pass covered the MAA, AMLI and Camden portfolios across the scope, downtown towers (Mosaic, Gables Republic Tower, The Kirby), Medical District / Maple Ave, Downtown Plano and Grandscape. Housing rules: 2BR, at least 1,100 sf, actual unit rows, a $2,100 baseline and the $2,200 all-in hard cap for apartments (garage charges count toward the cap), and a community parking garage (or a private/attached garage for a townhome, with townhomes listed only up to about $2,400). Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337. **Nothing was added this pass: no housing card, no gym and no supplement store.** Nothing already on the map was removed or changed.

### Added
None. Every candidate that met the price and size filters failed the garage rule or the upkeep/quality screen, so none was added (no quota; standards were not lowered).

### Checked and not added (housing)
- **Camden Farmers Market** (2210 Canton St, Dallas 75201): official Camden unit feed, Nov 22. Camden's total = base + $147/mo of required charges. E3 2/2 1,195 sf #1339 $1,796 total (now); F1 1,211 sf #3322 $1,916 total (Jan 1, 2027); E1 1,114 sf #1123 $1,856 total (Jan 22, 2027); B5 loft 1,426 sf #23437 $1,966 total (now). Official: three gated parking garages with direct floor-level access; "$350 or more off" if moved in by Dec 31. It passes price, size and garage, but was not added on upkeep: brightplace 3.7 (200+ reviews) with building quality 1.8, and reviews describe repeated vehicle break-ins in the secured garages, gates stuck open, hallway cleanliness, pet waste and elevator problems. That is the same pattern that kept The Continental and The Element off on Nov 21. Google shows 4.0 (676). The G2 townhome (1,641 sf) is $2,436–$2,526 total, over the ~$2,400 window, and the official site says townhomes get reserved parking *or* an attached garage.
- **Mosaic Dallas** (300 N Akard St, ZRS): official floor-plan pages, Nov 22. B4 1,228 sf #1923 $2,106 Total Monthly Leasing Price (Nov 27) and #1623 $2,124 (Dec 20); B3 1,195 sf #1609 $2,155; B2 1,172 sf #2408 $2,225 (Jan 18, 2027). Garage parking is a separate optional $60–$135/mo, so the cheapest row is about $2,166–$2,241 with parking. Not added on upkeep: ApartmentRatings 2.9 (134 reviews), brightplace 3.2 (building quality 2.7), and repeated reports of elevator outages, roaches, and break-ins and sideswipes in the tight garage.
- **ALMA on Maple** (6008 Maple Ave, 75235; formerly AMLI on Maple; CONAM): official floor plans list 22C 1,119 sf at $2,115 (available now; brightplace $2,120). That is face rent above the $2,100 baseline, and the official fee widget did not load, so mandatory fees are unverified. The official controlled-access garage is first come, first served, with reserved spaces extra. brightplace 4.2 overall but building quality 2.2, with broken gates and unauthorized access cited. 22D/22E (1,270–1,356 sf) are $2,220+ face. Pets: max 2, 50 lb (official), noted only.
- **MAA Medical District** (2222 Medical District Dr): MAA's all-in monthly price for 22E 1,121 sf starts at $1,693 (#011501). Not added: official parking is a surface lot plus attached/detached garages, with no community garage, and none of the listed 22E unit rows names a garage. Cherry/maple cabinet packages.
- **MAA Valley Ranch** (8001 N MacArthur Blvd, Irving): 22C 1,107 sf #002053 is $1,953 all-in, Jan 10, 2027. Not added: it is a garden community; "attached garages" and "Garage Parking" are marketed for the community, but the unit row lists no garage, and there is no community parking garage.
- Other MAA rows from the official site: **MAA McKinney Avenue** 2BR ≥1,100 sf from $2,625; **MAA Worthington** from $2,590; **MAA Bella Casita** (Las Colinas) from $2,628. **MAA Heights, MAA Meridian, MAA North Hall, MAA Las Colinas** had no 2BR at or above 1,100 sf listed. **MAA Uptown Village** 2BR units are under 1,000 sf ($1,925–$2,575, brightplace).
- AMLI official unit data, all over the cap: **AMLI Addison** rows of 1,100 sf or more from $2,762 total, **AMLI Treehouse** from $3,312.50, **AMLI Fountain Place** from $4,072, **AMLI Quadrangle** from $3,690.50.
- Camden official unit data: **Camden Victory Park** 2BR rows of 1,100 sf or more from $2,619 total (the $2,589 B2 is 1,057 sf). (Camden Henderson and the Camden Greenville townhomes are prior rejections and are still over the cap.)
- **Gables Republic Tower** (350 N Ervay): B5 #1408, 1,512 sf, is $2,156 base (brightplace/RentCafe, Nov 20) plus about $54.25/mo in listed add-ons, which is about $2,210 before garage parking. Over the cap. The official Gables site was not checked for fees.
- **Gables Park 17**: 2BR from $3,432 (brightplace). **Junction 15** (Downtown Plano): 2BR from $2,367 (brightplace). **880 LYN** (Las Colinas): 2BR from $2,585 total (official), and a private garage is $175. **Eastshore on Lake Carolyn**: 2BR from $2,537 (official). **Live Grandscape** (The Colony): 2BR 1,108 sf from $2,399 plus a $225/mo amenity fee.
- **The Kirby** (1509 Main St): there are no current 2BR prices from the official site or directories (directories show "ask for details"). Not evaluated further.

### Gyms and supplement stores
No gym or supplement store was added this pass.
- **Pinnacle Strength** (950 S Carrier Pkwy Suite 140, Grand Prairie 75051): official site lists 24/7 access, 6 Ghost combo racks, 4 power cages, Ohio bars, calibrated Eleiko powerlifting plates, Rogue competition bumpers and Arsenal Strength equipment in about 5,000 sf. Not added: Grand Prairie is outside the listed scope cities. It is a strong candidate if he wants Grand Prairie included.
- **Cratos Fitness** (Plano): the official domain (thecratosfitness.com) now redirects to a parked "/lander" page. Its operating status could not be verified from an official page, so it was not added.
- Supplements: Ultimate Sports Nutrition's official locations page lists only Dallas (mapped), Frisco (mapped), Keller, Burleson and Fort Collins. HercSupps still lists Plano (mapped), Richardson (mapped) and Melissa ("Opening Summer 2026", outside scope). No new independent store with a sourced multi-brand pre-workout selection turned up.

### Notes
- Dedup: none of the candidates above is on any layer (L2, APT, TH, THG, budget, Grapevine, gyms, supplements); Oak & Ellum is the former Elan City Lights and is already on L2. Counts are unchanged: L2 57, gyms 96, supplement stores 63.
- Apartments.com and HAR were not used (HAR search returned HTTP 403 from the box).
- No property, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-21 (America/Chicago) — daily update

Daily pass one day after the Nov 20 update. I looked only for new listings, units and businesses, and did not redo earlier rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Plano, Coppell, Las Colinas and nearby areas. This pass also covered downtown Main Street lofts and the Design District, which earlier passes had not reviewed. Housing rules: 2BR, at least 1,100 sf, actual unit rows, a $2,100 baseline and the $2,200 all-in hard cap for apartments, and a community parking garage (or a private/attached garage for a townhome, with townhomes listed only up to about $2,400). Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337. One housing card was added. No gym or supplement store was added. Nothing already on the map was removed.

### Added (orange L)
1. **Camden Design District**: 1551 Oak Lawn Ave, Dallas 75207 (Design District, near the Medical District and Victory Park; built 2009; 355 units per Yardi Matrix; Camden)
   - Official available-apartments page, Nov 21. Camden's total monthly rent is base rent plus $124/mo of required monthly charges. The page does not itemize them; Camden's FAQ describes a technology package (WhiteSky internet) and front-door valet trash.
     - **Kisabeth Large 2/2, 1,213 sf: #235 (floor 2) $2,183 total (base $2,059, 15-month term), available Jan 7, 2027.**
     - Miller 2/2, 1,344 sf: #389 (floor 3) $2,153 total (base $2,029), available now. #286 is about $2,263 total (Jan 15), which is over the cap.
     - Freesia (1,260 sf, $2,243), Vineyard (1,349 sf, $2,283) and Lucasso (1,469 sf, $2,353) totals are over the cap.
   - January availability is confirmed on the official page for #235. No move-in special was shown for this community. Zillow shows 2BR base rent from $2,029, which matches.
   - Parking type: community parking garage. Official: a 4-story parking garage open to residents first-come, first-served, with no listed charge; reserved spaces are an optional $15–$35 + tax per month. The Esri aerial at the address point shows a multi-level parking-deck roof wrapped by the apartment building. There are no attached garages.
   - Quality: official black granite, quartz bath counters, tile backsplash, chestnut cabinetry, stainless appliances, built-in desks, and full-size W/D in every home (official FAQ). The Kisabeth Large plan has split bedrooms, two walk-in closets and a balcony. The current official 2BR kitchen photo shows dark granite, gray subway tile and a skyline glimpse. The finishes are 2009-era, not a fresh renovation. There is a 24/7 fitness studio on site with free weights, strength machines and spin bikes (official). ApartmentRatings: 4.0 (124 reviews).
   - Pets: up to 3 per home with no weight limit, $500 fee and $25/mo per pet, and a restricted-breed list (official). ApartmentRatings' copy of the policy says these limits and fees do not apply to assistance animals.
   - Walk: Walk Score 63 / Transit 52 / Bike 59 as shown on Zillow. Trinity Strand Trail is next to the community.
   - Pin: Esri PointAddress for 1551 Oak Lawn Ave, 32.7957814, -96.8219682, which sits on the garage roof of the wrapped building in the aerial. Esri reverse-geocodes that point to a POI ("Decorative Center Dallas"), not the street address. Nominatim interpolates 1551 onto the Oak Lawn Ave frontage about 120 m east (OSM way/90990754). Camden's own page coordinates (32.7958865, -96.8239588) fall on the Trinity Strand Trail west of the building and were not used.
   - Commute: ~14 min est. from 8.3 mi straight-line (≈1.72 min per straight-line mile). This is not a live driving time.
   - Photo: official 2BR kitchen photo from Camden's media library, not unit #235.
   - Sources: [official available apartments](https://www.camdenliving.com/apartments/dallas-tx/camden-design-district/available-apartments), [official #235](https://www.camdenliving.com/apartments/dallas-tx/camden-design-district/available-apartments/kisabeth-large-floor-plan?unit=235&floor=14), [official FAQs](https://www.camdenliving.com/apartments/dallas-tx/camden-design-district/faqs), [Zillow](https://www.zillow.com/apartments/dallas-tx/camden-design-district/5Xhsf3/), [ApartmentRatings](https://www.apartmentratings.com/tx/dallas/camden-design-district_214741077775207/), [Yardi Matrix](https://www.yardimatrix.com/property-types/multifamily/dallas-suburban/camden-design-district-1551-oak-lawn-avenue-tx-75207--46209/). Apartments.com and HAR were not reachable today (Apartments.com 403; the HAR fetch timed out).
   - Reason: a 1,213 sf 2BR at $2,183 all-in that is available in January, with a free first-come community garage, in-unit W/D and a 4.0 review record. It is in the Design District, next to the Medical District area of the selected Maple District Lofts.

### Checked and not added (housing)
- **The Wilson** (1623 Main St, historic 1903 loft building, LyvWell/Brookfield): official SightMap, Nov 21: 2E #W-0206 is 1,447 sf at $1,988.78 total (now), and 2K #W-0808 is 1,577 sf at $2,068.78 (Dec 7). Garage parking is an extra $70–$175 per directories, which keeps it under the cap. Not added: the 2E plan's second bedroom has no exterior wall on the official floor plan, and in-unit W/D is not documented (the community lists on-site laundry rooms). RentCafe rates it 3.0 (parking 2.0, noise 2.0), with complaints about gates.
- **The Continental** (1810 Commerce St, LyvWell/Brookfield): 2C #C-0502 is 1,262 sf at $1,872.27, and 2E #C-0722 is 1,326 sf, east view, at $1,962.27 (both now). The 2BR tandem garage is $175 per directories. Not added on upkeep: RentCafe 3.0 (parking 1.5, amenities 2.0) with reviews of amenities closed for months, broken garage gates and elevators. About 40 cars were broken into in the garage in April 2024 (CBS Texas).
- **The Element** (1800 Main St, LyvWell/Brookfield): 2E #E-0560 is 1,270 sf at $2,001.25, plus parking of $100–$175. Not added: brightplace rates building quality 1.5 and maintenance 1.5, with reports of elevator outages, pests and closed amenities. ApartmentRatings has it at 2.9.
- **Modera Trinity** (2350 N Beckley): 2BR from $2,628.
- **4323 Dickason Ave #2** (Oak Lawn townhome, 2-car attached garage): $2,995, over the ~$2,400 townhome window.
- Townhome leads from directory searches: **325 Metropolitan Dr, Plano** has no active rental on HAR, which shows it as a 3BR on the appraisal record. **14563 Juliard Ln, Addison** and **1131 Bethel School Ct, Coppell** are closed/off market.

### Gyms and supplement stores
- **EōS Fitness Plano (6101 K Ave, 75074)** was not added. It is a big-box chain, and the official page title still says "Coming Soon" while listing 24/7 hours. There is no evidence it beats the mapped strength gyms.
- The supplement search returned only already-mapped independents (HercSupps, Bemoxie, Alpha Fuel) or Total Nutrition.

### Notes
- Dedup: Camden Design District / 1551 Oak Lawn Ave was not on any layer (L2, APT, TH, THG, budget, Grapevine). Counts: L2 56 → 57. Gyms (96) and supplement stores (63) are unchanged.
- No property, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-20 (America/Chicago) — daily update

Daily pass one day after the Nov 19 full sweep. I looked only for new listings, units and businesses, and did not redo the Nov 19 rejections. Scope was the mapped Dallas areas plus The Colony, Lewisville, Addison, Plano, Coppell, Las Colinas (including the Mandalay Canal) and nearby areas. Housing rules: 2BR, at least 1,100 sf, actual unit rows, a $2,100 baseline and the $2,200 all-in hard cap for apartments, and a community parking garage (or a private/attached garage for a townhome). Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337. One housing card and one gym were added. No supplement store was added. Nothing already on the map was removed.

### Added (orange L)
1. **Oak & Ellum**: 2627 Live Oak St, Dallas 75204 (Deep Ellum / Cityplace edge; built 2015; 424 units; Greystar)
   - Official B3 floor plan page, Nov 20: 2/2, 1,154 sf. **#13052 (Bldg 1, floor 3): $2,144.56 Total Monthly Leasing Price (base $2,001 on the 18-month term), available Dec 17, 2026.** It is the only listed 2BR at or above 1,100 sf. The other 2BR plans are 1,056–1,079 sf.
   - Fees: the official fee list's fixed mandatory monthly items add up to the $143.56 difference (internet $75, package $23, doorstep trash $25, trash admin $3, amenity $10, pest $5 + $2.56). Usage-based utilities and renters insurance are extra.
   - January availability is not confirmed (the listed date is Dec 17). Special: the official banner offers up to six weeks of free base rent, with a minimum term and restrictions. Zillow says it requires leasing within 48 hours of the tour. The net rent is not computed; the card uses the face total, which is above the $2,100 baseline and under the $2,200 cap.
   - Parking type: community parking garage. Greystar's official page lists a multi-level parking garage, and the Esri aerial at the address point shows a parking-deck roof wrapped by the building. Official terms: 1 open space per leaseholder, a second space $50/mo, reserved spaces $15–$60/mo optional.
   - Quality: official granite, espresso wood cabinetry, stainless appliances, plank floors, full-size W/D, walk-in closets. The current official gallery shows granite with subway-tile backsplash and a well-kept pool courtyard. 24-hour fitness center on site (official). Reviews were not verified today.
   - Pets: $500 fee, $25/mo per pet (official). The breed list on Zillow does not apply to qualified assistance animals.
   - Walk: Walk Score 90 / Transit 84 / Bike 64 as shown on Zillow.
   - Pin: Esri PointAddress for 2627 Live Oak St, 32.788524, -96.7904259. Nominatim matches OSM building relation 8701014, "Oak And Ellum", house number 2627.
   - Commute: ~17 min est. from 10.1 mi straight-line (≈1.72 min per straight-line mile). Not a live driving time.
   - Photo: official gallery kitchen photo, not unit #13052.
   - Sources: [official B3](https://oakandellum.com/floorplans/b3/), [official floor plans and fees](https://oakandellum.com/floorplans/), [Greystar](https://www.greystar.com/oak-&-ellum-dallas-tx/p_12969), [HAR](https://www.har.com/oak--and--ellum/apartment_5317A) (1,154 sf plan $2,125 base), [Zillow](https://www.zillow.com/apartments/dallas-tx/oak-and-ellum/Cn9K5G/). Apartments.com returned HTTP 403.
   - Reason: a 1,154 sf 2BR under the $2,200 all-in cap with a confirmed community garage, current granite and plank-floor finishes, Walk Score 90, and a location between Deep Ellum, Uptown and the Ross Ave corridor.

### Checked and not added (housing)
- **801 LasCo** (801 Lake Carolyn Pkwy, Irving): official unit feed shows B3ER #2066, 1,189 sf, at $2,181 base (Jan 15, 2027). The official fee sheet adds $50/mo of fixed fees ($10 amenity, $6 pest, $1 stormwater, $30 doorstep trash, $3 trash admin), for about $2,231 total, which is over the cap. B2D #3018 (1,175 sf) is $2,381.
- **Indie Deep Ellum** (2900 Canton St): B3 #137, 1,109 sf, $2,045 (Jan 6, 2027). Equity's own cost breakdown gives an estimated $2,190/mo before parking, and garage parking is a $125/mo add-on, so the total is about $2,315.
- **The Flynn at Live Oak**: 2BR totals from $2,494.56.
- **Banks Las Colinas** (900 Lake Carolyn): 2BR plans at 1,117 sf or more show "call for pricing" or $2,990 and up.

### Gyms and supplement stores
1. **Absolute Recomp Las Colinas** was added to the local-gym layer: 2000 Market Pl Blvd Suite 150, Irving 75063.
   - The pin blocker from Nov 10–19 is now resolved. The official location finder gives 32.9214088, -96.9725059, and Esri reverse-geocodes that point to 2000 Market Place Blvd (PointAddress). Esri forward-geocodes the address to a PointAddress about 10 m away, and Esri's Absolute Recomp POI is about 2 m away. Nominatim still names the building 2010 (OSM way/393782436).
   - Official page: open and staffed 24/7/365, strength floor, treadmills, stairs and bikes, posing room, locker rooms with private showers, men's and women's saunas. Not a claimed new opening.
- **Nutrition Nation** (2810 E Trinity Mills Rd #131, Carrollton): directory and AI-summary pages only. There is no official site or current pre-workout catalog, and the directory text mentions SARMs. Not added.
- The gym search only returned already-mapped or already-rejected gyms (BMF Uptown, Muscle Temple).

### Notes
- Dedup: Oak & Ellum / 2627 Live Oak St and Absolute Recomp Las Colinas / 2000 Market Pl Blvd were not on any layer (L2, APT, TH, THG, budget, Grapevine, gyms, supplements). Counts: L2 55 → 56. Gyms 95 → 96. Supplement stores unchanged at 63.
- No property, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-19 (America/Chicago) — daily update

First daily pass since Nov 14 (the Nov 15–18 runs failed on a usage outage), so anything that appeared after The Canal commit was in scope. Swept the mapped Dallas areas plus The Colony, Lewisville, Addison, Plano, Coppell, Las Colinas / Cypress Waters and Grapevine for apartments and townhomes, gyms, and independent supplement stores. Housing rules: 2BR, at least 1,100 sf, actual unit rows (not "starting at") with a $2,100 baseline and the $2,200 hard cap for apartments, and a community parking garage (or a private/attached garage for a townhome). Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs and 2403 N Washington #337. One housing card was added. No gym or supplement store was added. Nothing already on the map was removed.

### Added (orange L)
1. **Gateway East at the Arts District** — 910 Texas Street, Dallas 75204 (Bryan Place, between Deep Ellum, the Arts District and the Ross Ave corridor; built 1999, about 419–420 units in 15 four-story brick buildings)
   - Official available-units page, Nov 19 (Total Monthly Leasing Price = base rent plus all fixed mandatory monthly fees, about $153.50/mo; low end of each row on the 16-month term):
     - The Live Oak with Garage, 2/2, 1,139 sf, private attached garage: **#2321 $1,853.50 total (base $1,700), available Jan 3, 2027**; #1921 $2,003.50 (base $1,850), available Jan 2, 2027; #1721 $1,857.50 (Dec 17); #1824 $1,853.50 (Dec 28).
     - The Pearl, 2/2, 1,152 sf: #0218 $1,938.50, available Jan 11, 2027; #0244 $1,790.50 (Dec 23).
     - The Ross, 2/2, 1,189 sf: #2434 and #1734 $1,814.50 (Dec 4 / Dec 10).
   - January availability is confirmed on the official page for #2321, #1921 and #0218. No move-in special was listed on the pages checked. RentCafe showed the same plan prices; brightplace's $1,850 for #1921 is base rent, not the total.
   - Parking type: community parking garage. HAR lists a community parking garage, and a multi-level deck wrapped by the buildings next to the pool is visually confirmed on the Esri aerial at the address point. The "with Garage" plans add a private attached garage (official); HAR also lists private detached garages at $125/mo.
   - Quality: official granite, stainless, under-cabinet lighting, farmhouse sinks, full-size W/D, 9-ft ceilings with crown molding; fireplaces, islands and loft/townhouse-style plans in select homes. The current official photo set shows white shaker cabinets, light granite, tile backsplash, plank floors and tiled tub/shower surrounds in brick buildings that look well kept.
   - Reviews (noted on the card): brightplace 3.7/5 (200+ reviews; location and amenities strongest; mixed notes on hallway upkeep, maintenance follow-through, gate/garage access and noise). RentCafe 4.0 (5 reviews).
   - Pets (RentCafe property policy): all dog breeds, ages and sizes; pet interview; $400 fee and $20/mo per pet; 2-pet limit. Assistance-animal accommodations are handled separately.
   - Walk: Walk Score 77 / Transit 79 / Bike 61 as shown on the RentCafe listing. On-site fitness center per HAR and the official photos.
   - Pin: Esri PointAddress for 910 Texas St, 32.7912327, -96.7909048. Esri reverse-geocodes it to 910 Texas St (#235 subaddress), and Nominatim reverse-geocodes it to OSM apartments building way/464129281, house number 910.
   - Commute: ~17 min est. from 10.0 mi straight-line (≈1.72 min per straight-line mile, the same ratio as the Nov 14 cards). Not a live driving time.
   - Photo: official community exterior from the property's RentCafe media set, not a specific unit.
   - Sources: [official available units](https://www.gatewayeastartsdistrict.com/availableunits), [official floor plans](https://www.gatewayeastartsdistrict.com/floorplans), [HAR](https://www.har.com/gateway-east-at-arts-district/apartment_9483A), [RentCafe](https://www.rentcafe.com/apartments/tx/dallas/gateway-east-at-the-arts-district/default.aspx), [brightplace #1921](https://www.brightplace.ai/property/tx/dallas/gateway-east-at-the-arts-district/units/d4b0e79b-e347-4a7e-ae0d-2d4618ce6495). Apartments.com timed out from both fetch paths today.
   - Reason: a sub-$2,100 total 1,139 sf 2BR with its own attached garage plus a confirmed community garage, January move-ins on the official page, current renovated finishes, and a Ross Ave / Arts District location.

### Checked and not added (housing)
- **The District at Cypress Waters** (3211 Scotch Creek Rd): Parson's Green TH-B1 townhome, 2/2.5, 1,263 sf, $2,135, is waitlist only. Other 2BR/townhome rows are $2,259–$2,656.
- **Bleecker Street at The Sound** (Cypress Waters): official site has a parking garage, but 2BR listings start around $2,314. **Sage Hill at Cypress Waters**: 2BR plans from $2,420 on HAR.
- **Monterra Las Colinas**: 2BR units $2,218–$2,459 (brightplace, Nov 12). **Lakeside Urban Center**: B3 1,154 sf from $2,171 base on Apartments.com, before mandatory fees. Same result as Nov 14.
- **4110 Fairmount** (Oak Lawn): B1 is 1,099 sf, just under the size floor. B2 1,161 sf is $2,228.
- **Lantower Midtown**: 2BR $2,073–$2,516 base plus about $274/mo in listed fees (the $50 garage fee is included in that). #428 alone is $2,441.
- **Mirasol Park Lane**: 2BR $2,289–$2,584 plus $158/mo in mandatory fees.
- **Trailwinds Grapevine**: B2 #05-307 is $2,140 plus about $237/mo in listed fees. Over the cap. Garage type is not documented as a community garage.
- **Windsor Lakeyard District** (The Colony): B1 is 1,093 sf, and parking is detached garages, not a community garage. **Terra** (The Colony): 2BR from $2,180, with tuck-under garages only.
- **Halcyon / Platinum Castle Hills** (Lewisville): 1,165 sf rows from $1,766 base, but parking is attached/detached garages and carports, with no community garage.
- **Cortland Galleria**: brightplace shows a 2BR at $2,200 for Jan 9, already at the cap before any mandatory fees. Not verified on the official site. **Cortland at Castle Hills**: 2BR totals $2,191–$2,275 (already rejected Nov 14).
- **Landmark on Lovers** and **MAA Katy Trail**: 2BR January units are $2,257–$2,950.
- **Cityplace Heights** (B2 1,189 sf from $1,760, one month free through Dec 15) and **Vitruvian West** (B2G-III 1,129 sf, Jan units) are already on the map (L2 / budget layer), so they were not duplicated.
- HAR Irving rental search: older Las Brisas / Valley Ranch condos (1981–1985) were left off on quality. 4236 Cuesta and 2625 Encina #4 are already on the garage-townhome layer.

### Gyms and supplement stores
No gym or supplement store was added this pass.
- **Absolute Recomp Las Colinas** (2000 Market Pl Blvd Suite 150, Irving): the official page still shows it open and staffed 24/7 with a strength floor and saunas. It is still unpinned because no geocoder or OSM feature resolves to 2000. Nominatim interpolates onto the Market Place Blvd centerline, its reverse geocode is 2010 (OSM way/393782436), and Esri returns only the street.
- **Strength Society** (Farmers Branch): the official site (strengthsocietydtx.com) returned HTTP 500/404 and a hostname-mismatched certificate today. Equipment and status are still not verifiable from an official page.
- **OAKFIT** (Addison) is a coached training business, not an open gym. **LiftHER** (Inwood Village) is a women-only class studio. **Trophy Fitness Uptown** is a general multi-location club, with no evidence it beats the mapped strength gyms.
- **Nutritec Sport Supplements** (11206 S Pipeline Rd, Euless): directory listings only. There is no official page and no current pre-workout inventory, so it was not added.
- No new independent supplement store with a current multi-brand pre-workout catalog turned up in Irving, Coppell, Grapevine/Euless, Carrollton, Farmers Branch, Richardson, Garland, Addison, Plano or Dallas. The searches only returned already-mapped shops (Alpha Fuel, HercSupps, Bemoxie, 5 Star, Luxx, Ultimate Sports Nutrition) or chains (GNC, Vitamin Shoppe, Total Nutrition).

### Notes
- Dedup: Gateway East / 910 Texas St was not in L2, APT, TH, THG, budget or Grapevine. Counts: L2 54 → 55. Gyms (95) and supplement stores (63) are unchanged.
- No property, gym or store contact, applications, tours, memberships or payments from this pass.

## 2026-11-14 (America/Chicago) — The Canal

Added **The Canal** (UDR) at 2061 Wittington Place, Farmers Branch 75234, at your request. This morning’s daily pass skipped it only because a garage stall pushed the 2BR over the old $2,100 cap. The apartment cap is now $2,200 all-in; it is added even though a detached garage lands at/slightly over that cap.

1. **The Canal** — 2061 Wittington Place, Farmers Branch 75234 (built 2019; about 638 units / 4 stories)
   - Official 2BR starting rent $1,911 (advertised/base, Nov 14). Official estimated monthly charges: valet trash $40, technology $70, 2BR package lockers $15, pest $1, plus parking lot $40 ($166; about $2,077 all-in with lot parking).
   - Official parking: reserved parking garage $50/mo, detached garage $165/mo, reserved detached $170/mo. If a garage stall replaces the $40 lot fee, starting 2BR all-in is about $2,087 with reserved parking garage, or about $2,202 with a detached garage. If the lot fee still applies with a garage, add $40. Confirm with leasing which parking charge applies.
   - Official special: $1,850 off January’s rent if you move in by Nov 17, 2026, 12-month term, select apartments.
   - Official pricing page updated 5:30 PM CT Nov 14; individual unit rows did not display in the static fetch. A Nov 13 directory listing showed 2BR plans from 980–1,338 sf, from $1,911 (B2C, 1,027 sf, Dec 15) through $2,176 (B2M, 1,338 sf, Nov 28). Confirm current unit availability with leasing.
   - Official granite counters in white, grey, or espresso finish packages (color depends on the package). Stainless appliances, 42-inch cabinetry, wood plank flooring.
   - Official parking garage plus attached/detached garages; parking lot $40.
   - Pin: 32.917259, -96.909232 (published community coordinates at 2061 Wittington Pl; a Nominatim hit at this address is a neighboring storage listing and was not used). Commute ~6 min est. from 3.7 mi straight-line.
   - Photo: official courtyard/clubhouse exterior from the UDR site, not a specific unit; [photos and tours](https://www.udr.com/dallas-apartments/farmers-branch/the-canal/photos-and-tours/).
   - Sources: [official site](https://www.udr.com/dallas-apartments/farmers-branch/the-canal/), [apartments and pricing](https://www.udr.com/dallas-apartments/farmers-branch/the-canal/apartments-pricing/), [official expenses sheet](https://www.udr.com/generatepdf/apartmentexpenses?pid=101), [Realtor.com (year built 2019)](https://www.realtor.com/rentals/details/2061-Wittington-Pl_Farmers-Branch_TX_75234_M71690-54062).

### Notes
- Official address is Farmers Branch, near Las Colinas / Irving. No property contact, applications, or payments from this pass.
- Public cards use only the approved assistance-animal line.

## 2026-11-14 (America/Chicago) — Legacy West area, Saturday tour pass

Added Legacy-area 2BR matches at or under the $2,200 apartment cap after you said you would not pay over $2,200 for an apartment (townhomes may go higher). Parking is noted from listings but was not used as a filter. Tour hours below are for Saturday, Nov 14, 2026.

1. **Cortland West Plano** — 8205 Towne Main Drive, Plano 75024 (built 2003)  
   - Official all-in: Princeton 2/1 from $1,927 available now; Celina 2/2, 1,008 sf, from $2,047 available now.  
   - Granite on select (color not confirmed). Private attached/detached garages available.  
   - Office open today 10 AM–5 PM. [Available apartments](https://cortland.com/apartments/cortland-west-plano/available-apartments/)

2. **Cortland Legacy** — 5275 Town and Country Boulevard, Frisco 75034 (built 2014; The Star / Legacy Commons)  
   - Official all-in: Hall Park 2/2, 1,045 sf, from $1,929 (Nov 28); Legacy West 2/2, 1,166 sf, from $2,069 (Nov 18).  
   - Official granite (color not confirmed). Official limited-access parking garage.  
   - Office open today 10 AM–5 PM. [Available apartments](https://cortland.com/apartments/cortland-legacy/available-apartments/)

3. **Legacy Village Apartment Homes** — 7001 Parkwood Boulevard, Plano 75024 (built 2007; in the Shops at Legacy)  
   - Official 2BR from $1,529 (interactive map also showed from $1,543). Directories: Castello/Florence 2/2, 957–1,083 sf, units available now.  
   - Official specials through Nov 19 (12-month): up to 6 weeks off, one month off, or $400–$600 off the first month, depending on the home.  
   - Official granite or quartz (color not confirmed). Official parking garage.  
   - Office open today 10 AM–5 PM. [Official site](https://www.udr.com/dallas-apartments/plano/legacy-village-apartment-homes/)

4. **Camden Legacy Park** — 6600 Preston Road, Plano 75024 (built 1996)  
   - Official: B1 2/2, 985 sf, from $1,919 (Dec 30); B2 989 sf from $1,939 (Dec 10); 1,070 sf from $1,969. Trash/tech included in the total monthly rent.  
   - Remodeled kitchens listed with white quartz; attached private garage in every home.  
   - Office hours listed Saturday 10 AM–5 PM. [Available apartments](https://www.camdenliving.com/apartments/plano-tx/camden-legacy-park/available-apartments)

5. **Villas at Legacy** — 5301 West Spring Creek Parkway, Plano 75024 (built 1999)  
   - Official B4 2/2, 1,189 sf, total from $2,176.49 (15-month). B3 from $2,285.49 is over the apartment cap.  
   - Granite per directories. Garages listed by directories.  
   - Office hours listed Saturday 10 AM–5 PM. [Floor plans](https://villasatlegacy-plano.com/floorplans)

6. **Creekside at Legacy** — 6300 Windcrest Drive, Plano 75024 (built 1997)  
   - Official floor-plans page did not display rents. HAR: 2/1 from $2,027; 2/2, 1,218 sf, from $2,155.  
   - Official attached/detached garages. Counter material not named on the official site.  
   - Office open today 10 AM–5 PM. [Floor plans](https://www.creeksideatlegacy.com/apartments/tx/plano/floor-plans)

7. **Windsor West Plano** — 2100 Legacy Drive, Plano 75023 (built 2023)  
   - Official 2BR totals from $2,192. Official townhome 2BRs at this community start higher (directories/HAR about $2,559–$3,458) and were listed, not separately pinned.  
   - Official granite. Official parking garage; townhomes have private attached garages.  
   - Office hours listed Saturday 10 AM–5 PM. [Official site](https://www.windsorcommunities.com/properties/windsor-west-plano/)

### Already on the map in this area
Legacy North, MAA Legacy (official 2BR from $1,765 this morning), Windsor Metro West, and Windsor Preston were left in place.

### Townhomes over $2,200 (listed, not added unless at or under about $2,400)
- **Windsor West Plano townhomes** — directories/HAR 2BR townhomes from about $2,559–$3,458 with private attached garages; over the ~$2,400 map window.  
- **LVL29 at Legacy West** — official TH-1 2/2.5, 1,454 sf, from $5,149; TH-2 1,838 sf. Far over.

### Checked and not added (apartments over $2,200, 55+, or unclear all-in)
- Core Legacy West luxury is well over the apartment cap: **The Grand at Legacy West** official 2BR from $2,625, **LVL29** from $3,268, **Instrata at Legacy West** from about $3,947.  
- **Domain at The Gate**, **Cadence at Frisco Station**, **Bexley Frisco Station**, **SkyHouse Frisco Station**, and **Legacy Estates at Frisco** (official all-in from $2,285) start above $2,200.  
- **Windsor at Legacy** (6400 Windcrest) official totals were not clearly posted; directories show 2BR base from $2,111, so all-in may exceed $2,200. Official quartz. Office Saturday 10 AM–5 PM if you want to confirm.  
- **Mariposa at Communications Parkway** and **McDermott 55 / McDermott Crossing** are 55+ communities.  
- **AMLI West Plano** is on Parker Road (75093), outside the Legacy area for this pass.

### Notes
- No property contact, applications, or payments from this pass.

## 2026-11-14 (America/Chicago) — daily update

Daily sweep of the mapped Dallas areas plus The Colony, Lewisville, Addison, Plano, Coppell, Las Colinas and nearby areas. I searched apartments and townhomes, gyms, and independent supplement stores. Housing rules: 2BR, about 1,100 sf or more, an actual unit or floor-plan price of $2,100 or less, and a community parking garage (or a private/attached garage for townhomes). Quality had to match the selected listings. The cap was not raised. Aerials stayed internal working files.

### Added (orange L)
1. **Station at Old Town** — 502 E College St, Lewisville 75057 (built 2021, formerly Aura Old Town; about 286 units / 4 stories; Fogelman)  
   - Official B2 unit rows (2/2, 1,174 sf; totals include about $53/mo of required monthly fees):  
     - #380: $2,044 total (base $1,991, 13-month), available Jan 7, 2027. This is the only listed unit with confirmed January availability.  
     - #186: $2,058 total (base $2,005, 11-month), available now.  
     - #280: $2,091, available Nov 16.  
     - #480 and #473: $2,093.  
   - Special: no rent until Feb 1, 2027 if you move in by Nov 25 (select homes/terms). That does not fit a January move.  
   - Garage space cost was not verified.  
   - Parking type: parking garage. The official amenities list a multi-level parking garage with elevator, and the structured deck inside the wrap building is visually confirmed on the Esri aerial.  
   - Quality: current official/listing photos show two-tone flat-panel cabinets, light granite, tile backsplash, wood-style floors, a frameless glass shower and a walk-in closet. This is a 2021 build at the level of the selected listings.  
   - Reviews: about 3.6/5 (≈140 reviews) and 4.0/5 on RentCafe. Maintenance is described as responsive; upkeep/hallway cleanliness is mixed and the garage is described as tight. These are noted on the card.  
   - Pets: max 2, $350 one-time, $25/mo per pet; a breed list applies. Assistance-animal accommodations are handled separately.  
   - Pin: Nominatim result for 502 E College St, 33.0491378, -96.9890508. Reverse geocode names 502 East College Street. The point is an address point on College St at the building's northwest corner. Esri's PointAddress for 502 is about 15 m away.  
   - Photo: official pool-deck community photo, not a specific unit.  
   - Sources: [official B2 plan](https://www.stationatoldtown.com/floorplans/b2), [amenities](https://www.stationatoldtown.com/amenities), [photo gallery](https://www.stationatoldtown.com/photogallery).  
   - Commute: ~22 min est. from 12.8 mi straight-line.  
   - Reason: a newer garage community under the cap with a confirmed January unit and current official finishes.  
2. **Windsor Preston** — 7950 Preston Road, Plano 75024 (built 2019, formerly Alta 289; about 288 units / 4 stories; Windsor Communities)  
   - Official availability: B3 #1050, 2/2, 1,143 sf, first floor.  
     - $2,035 Total Monthly Leasing Price (base $1,927 + $108 mandatory monthly fees), 9-month term, available Jan 26, 2027.  
     - No unit special is listed.  
   - Costs overview: garage parking is optional at $35/mo unreserved (about $2,070 with it) or $50/mo reserved. Pet fee $500 and pet rent $40/mo per pet.  
   - B4 #1045 (1,198 sf) is $2,163 total and over the cap.  
   - Parking type: parking garage. The official site lists a multi-level parking garage with direct access to temperature-controlled corridors, and the wrap garage deck is visually confirmed on the Esri aerial.  
   - Quality: official quartz counters with patterned tile backsplash, white shaker cabinets, Energy Star stainless appliances, frameless glass showers (select) and a 4.1/5 rating on the official site.  
   - Walk Score 65 and Transit Score 26 per Apartment List.  
   - Pin: Esri PointAddress for 7950 Preston Rd, 33.0851008, -96.80256. It lands on the property's OSM parking structure and Esri reverse-geocodes to 7950 Preston Rd. The Nominatim hit (33.0848059, -96.8036299) is an interpolated point on the Preston Rd centerline about 100 m west, so it was not used.  
   - Photo: official model kitchen, not unit #1050.  
   - Sources: [official floor plans/availability and costs overview](https://www.windsorcommunities.com/properties/windsor-preston/floorplans/), [official site](https://www.windsorpreston.com/), [gallery](https://www.windsorcommunities.com/properties/windsor-preston/gallery/), [Apartment List](https://www.apartmentlist.com/tx/plano/windsor-preston).  
   - Commute: ~29 min est. from 16.8 mi straight-line.  
   - Reason: a 2019 garage community with quartz finishes and a sub-cap 2BR available in late January.

### Checked and not added (housing)
- **The Louis Las Colinas** (871 Lake Carolyn): the cheapest ≥1,100 sf 2BR (B4 #393) is $2,234.77 total including $150.77 of mandatory fees. Over the cap.
- **Alesio Urban Center** (385 E Las Colinas Blvd): it passes the hard filters. Bella Tower VI #0273 is 1,225 sf at $1,805, plus about $114.80/mo in fixed fees and a $75 garage charge, and two decks are confirmed on the aerial. It was rejected on maintenance quality: about a 3.4/5 rating, with reviews citing roaches, water damage and slow maintenance.
- **Allura Las Colinas**: official B1 (1,200 sf) is $2,195. Lower Rent.com figures were not corroborated by the official site.
- **AMLI Campion Trail**: C6 (1,211 sf) is $2,535.50 total. C4 is under 1,100 sf, and C5/C5G (attached garage) had no availability.
- **Lakeside Urban Center**: B3 (1,154 sf) is from $2,171.
- **Cortland at Castle Hills**: 2BR totals are from $2,185.
- **Valor at the Realm**: plans of 1,100 sf or more are from $2,140.
- **Legacy Village / Acqua** (UDR, Plano): Aqua-Capri #7406 is 1,178 sf at $1,807. The official parking list covers covered, detached/private garage and reserved parking, with no community garage, and the aerial could not tie a deck to the building. Garage not confirmed.
- **Modera Trailhead**: market 2BR is from $2,850, and the cheaper units are income-restricted.
- **Byron Bay at the Sound** (Cypress Waters): the official site confirms garage parking but shows no official prices. HAR ($2,175+) and UMoveFree conflict.
- **Maple at Med Center**: no unit prices are shown. Official finishes are espresso cabinets and black appliances (select), with income-guideline units.
- **Arrive West End** (800 Ross): unit 3101 is 1,200 sf at $1,924 (18-month), with an official parking garage. Near-miss on quality: the kitchen photos show espresso cabinets and mixed black/stainless appliances, and they are virtually staged.
- **The Canal** (UDR, 2061 Wittington Pl, Farmers Branch): B2J #0325 is 1,197 sf at $1,951 base (13-month, Dec 9). The official parking table lists "Parking Lot $40/month (Required)" plus $70/mo technology rent, which brings it to about $2,061 before the $50 reserved parking garage space. With the garage it is over the cap, and other mandatory fees are unverified.
- **Jada Legacy Central**: B2/B3 show no price or availability, and B1 is under 1,100 sf.
- **Luxia Preston**: B2 total is $2,154+.
- **Savoye / Vitruvian West**: already on the budget layer, so not duplicated.

### Gyms and supplement stores
No gym or supplement store was added this pass.
- **Muscle Temple Lifting Club** (Irving): the official site gives 24/7 member access and staffed hours, but lists no address or equipment. The only equipment list (Mammoth Strength) is a templated list identical to other gyms, so it is not evidence.
- **Strength Society** (13500 Midway Rd #100, Farmers Branch): the official site returned errors and timeouts today, so its operating status and equipment could not be verified from an official page. The Mammoth listing is the same templated equipment list. Re-check later.
- **JD Iron Gym** (Carrollton): only third-party directories. No official page or equipment evidence.
- **BMF Uptown** (2626 Howell St, opening Nov 14, 2026): a coached class studio, not an open gym, and its equipment was not documented.
- **Supplement stores**: searches in Irving/Las Colinas/Valley Ranch, Carrollton, Addison, Coppell, Plano/Frisco and Uptown turned up only chains or already-mapped independents (HercSupps, Alpha Fuel, Fit Core, Bemoxie, Ultimate Sports Nutrition). The Nutrishop Uptown/Plano listings are no longer in Nutrishop's current Texas directory.

### Notes
- Dedup: neither added property was already in L2, APT, TH, THG or budget. Entry counts went from L2 44 → 46. Gyms (95) and supplement stores (63) are unchanged.
- No property, gym or store contact, applications, tours or payments from this pass.

## 2026-11-13 night (America/Chicago) — Radius Turtle Creek area

Added Radius Turtle Creek at your request, then swept Turtle Creek, Oak Lawn, Cedar Springs, the Uptown edge, and Lemmon for 2BR communities priced within about ±$150 of Radius’s lowest advertised 2BR ($2,182, so roughly $2,032–$2,332). Parking was listed on cards when a source stated it, but it was not used as a filter for this pass.

1. **Radius Turtle Creek** — 3604 Cedar Springs Road, Dallas 75219 (built 2001; about 164–165 units / 4 stories)  
   - Official floor-plan listing: Highland Park 2/2, 1,247 sf, from $2,182 (wait list). Available now: Preston Hollow 2/2, 1,152 sf, from $2,265 on a 15-month term. Advertised rent is not all-in.  
   - Granite/stone counters per directories (color not confirmed); official amenities do not name the stone.  
   - Parking (as listed, not aerial-checked this pass): official complimentary parking, one standard space per leaseholder; directories and a 2016 acquisition article describe a below-grade two-level parking garage.  
   - Sources: [official floor plans](https://www.radiusturtlecreek.com/dallas/radius-turtle-creek/conventional/), [amenities](https://www.radiusturtlecreek.com/dallas/radius-turtle-creek/amenities/), [photos](https://www.radiusturtlecreek.com/dallas/radius-turtle-creek/photos/).  
   - Commute: ~15 min est. from 8.5 mi straight-line. Slightly over the $2,100 cap; added at your request.

2. **The Fairmount at Oak Lawn** — 4210 Fairmount Street, Dallas 75219 (built 2015; about 368 units / 5 stories)  
   - Official floor plans: B1 2/2, 1,028 sf, Total Monthly Leasing Price starting at $2,045 (base $1,977, 13-month). Official special: up to 6 weeks free on select homes.  
   - Official granite and quartz counters (color not confirmed on standard homes); select upgraded interiors have marble-veined quartz.  
   - Parking (as listed): official limited-access parking garage.  
   - Sources: [official floor plans](https://www.fairmountoaklawn.com/floorplans), [amenities](https://www.fairmountoaklawn.com/amenities).  
   - Commute: ~14 min est. from 8.0 mi straight-line. About 0.6 mi from Radius. Under $2,100 and within the similar-price window.

3. **Gables Katy Trail** — 2821 Carlisle Street, Dallas 75204 (built 1986; about 157–158 units)  
   - Official community page: 2BR Total Monthly Cost of Rental starting from $2,300.29. Directories/HAR list 2/2 plans at 931 and 956 sf.  
   - Granite counters per directories (color not confirmed); official community page does not name the stone.  
   - Parking (as listed): official unreserved parking included; directories describe a two-level resident parking garage.  
   - Sources: [official community page](https://www.gables.com/community/528475), [official fees](https://www.gables.com/community/528475/fees).  
   - Commute: ~16 min est. from 8.9 mi straight-line. About 0.5 mi from Radius. Within about $150 of Radius’s lowest advertised 2BR.

### Checked and not added
- **4123 Cedar Springs** — official 2BR totals from $1,942, more than $150 below Radius.  
- **Park West** (3109 Douglas) — official 2BR from $1,863; some larger plans (B2 from $2,038, B5 from $2,273) fall in the window, but the community’s starting 2BR is below the similar-price range.  
- **Villas at Katy Trail** — official B2 from $1,889.  
- **Paréa Oak Lawn** and **Maverick Oak Lawn Townhomes** — official/locator 2BRs start well below the window.  
- **The Dylan** (4533 Cedar Springs) — official 2BR totals from $2,444.  
- **THIRTY377** — official about $2,380, a little above the +$150 line.  
- **Griffis Oak Lawn** — official available 2BRs from $2,516 (Sylvestor 2BR was shown as unavailable).  
- **Gallery at Turtle Creek** from about $2,512, **Windsor Turtle Creek** official totals from $3,045, **MAA Katy Trail** from about $2,830, **L2 Uptown** from about $2,765, and **The Alton** far above.  
- Individual condo/unit rentals (for example on Rawlins, Reagan, Turtle Creek Blvd, Lomo Alto, and Holland) were not added as community pins.  
- **4539 Cedar Springs** and other already-mapped nearby pins were left in place.

### Notes
- No property contact, applications, or payments from this pass.

## 2026-11-13 night (America/Chicago) — near-$2,100 garage adds

Added two more garage-qualified 2BR communities after the cap was loosened to about $2,150 at your request. Official prices were re-checked this evening.

1. **Shoreview Flats** — 10151 Shoreview Road, Dallas 75238 (built 2020; about 235 units / 4 stories)  
   - Official floor plans: B1 2/2, 962 sf, Total Monthly Leasing Price $2,128 (base $2,090, 10-month). Official totals include mandatory monthly fees. Larger 2BR totals start at $2,216.  
   - Official granite counters in Surf White.  
   - Parking type: parking garage (visually confirmed on Esri aerial; official enclosed resident garage).  
   - Sources: [official floor plans](https://shoreviewdallas.com/floorplans/), [amenities](https://shoreviewdallas.com/amenities/), [FAQ](https://shoreviewdallas.com/faqs/).  
   - Commute: ~23 min est. from 13.0 mi straight-line. Slightly over the $2,100 cap; added at your request.

2. **Modena** — 8275 Walnut Hill Lane, Dallas 75231 (built 2016; about 230 units / 5 stories)  
   - Official floor plans: B1.1 1,093 sf and B1.3 1,202 sf starting at $1,950, available now (under $2,100). Earlier aggregator figures of about $2,110–$2,310 were higher than this official starting rent. Advertised rent is not all-in.  
   - Granite counters per Apartments.com (color not confirmed); official amenities describe chef-style kitchens but do not name the stone.  
   - Parking type: parking garage (visually confirmed on Esri aerial; official amenities list garage parking and reserved parking).  
   - Sources: [official floor plans](https://www.modenadallas.com/floorplans/), [amenities](https://www.modenadallas.com/amenities/).  
   - Commute: ~18 min est. from 10.0 mi straight-line. About 0.3 mi from The Sevens.

### Checked and still not added
- **LENOX Lake Highlands** — official parking is a surface lot plus optional reserved garages ($200/mo) and carports, not a community parking garage. Official 2BR totals now start at $2,168.  
- **The Lookout** remains official from $2,296, and **Renaissance at Preston Hollow** from about $2,211, both above the ~$2,150 window.

### Notes
- No property contact, applications, or payments from this pass.

## 2026-11-13 night (America/Chicago) — Greenville-to-635 ZIP sweep, Belclaire added

Continued the broader ZIP sweep of the Greenville Ave corridor from Ross to I-635 (75206, 75214, 75231, 75238, 75243, 75225, 75230) and the remaining requested areas (75204, 75246, 75218, 75228). Apartments.com search pages returned 403 and Apartment List ZIP pages did not paginate in the scraper, so this pass used official sites plus Apartment List neighborhood pages, RentCafe, HAR, Realtor.com, and UMoveFree. Apartments still needed a visible community parking garage; townhomes could pass with a private or attached garage. Pre-1990 low-quality product was not added even when a private garage existed.

### Added (1)
1. **Belclaire** — 5600 SMU Boulevard, Dallas 75206 (built 2012; about 416 units)  
   - Realtor.com 2BR B1 871 sf from $1,715 (official floor-plan page did not display unit rents in the scraped view). Official quartz counters (color not confirmed).  
   - Parking type: parking garage (visually confirmed on Esri aerial; official site describes a multi-level / two-level parking garage).  
   - Sources: [official site](https://www.belclaireluxuryliving.com/), [floor plans](https://www.belclaireluxuryliving.com/apartments/tx/dallas/floor-plans).  
   - Commute: ~17 min est. from 9.7 mi straight-line. About 3.0 mi from Gatsby on Ross.

### Reviewed / not added (highlights)
- **The Callie** (8025 Forest Ln, 75243, built 2016) — official 2BR Villa from $1,677 and Stack 2/2.5 townhome-style from $2,098, quartz counters. Official parking is one space per leaseholder plus leasable garages or covered spots, not a community parking garage. Not added.
- **District at Greenville** (11911 Greenville Ave, 75243, built 2009) — official 2BR from $1,446, but Esri aerial shows 3-story buildings with surface lots; official/HAR parking is carports and private detached garages, not a community structured garage.
- **Shoreview Flats** (10151 Shoreview Rd, 75238, built 2020) — official enclosed resident garage, visually a wrap/podium mid-rise, but official 2BR totals start at $2,128. Not added (over cap).
- **Lakewood Flats** (7425 La Vista, 75214, 2012–13) — official townhomes with attached garages start about $2,769, over cap. Apartment 2BRs may be under the cap but official parking is carports plus attached/detached garages, not a community structured garage.
- **Chimney Hill** (9637 Forest Ln, 75243) — garden buildings with surface lots; no community garage.
- **5609 SMU Blvd (Shelby condos)** — individual condo 2/2 listings about $1,900 with an attached garage on some units, immediately next to Belclaire. Not added as a separate community pin.
- **Halston** (8850 Ferguson, 75228, 1987) — surface/covered parking, pre-1990; a directory “garage” note was not official. Not added.
- **L2 Uptown** (2828 Lemmon, 75204) — official garage, but official 2BR from about $2,765. **Renaissance at Preston Hollow** (75225) — garage, 2BR from about $2,211. Both over cap.
- **Highlands Creek**, **The Trellis**, **Paxton**, and the Bellmar / Markville garden cluster — under cap but surface, carport, or covered lots only.

### Notes
- Working inventory and Esri aerials were kept as internal working files, not published on the map.
- No property contact, applications, or payments from this pass.

## 2026-11-13 night (America/Chicago) — Greenville corridor to I-635, first adds

Started a broader ZIP sweep of the full Greenville Ave corridor from Ross Ave north to I-635 (Lower and Upper Greenville, Lovers, Skillman, Northwest Hwy, Lake Highlands west, Walnut Hill, Royal, and Forest near Greenville), covering 75206, 75214, 75231, 75238, 75243, 75225, and 75230, plus the earlier Ross / White Rock / Midtown ZIPs. Same rules: 2+ bedrooms, under $2,100, apartments only with a community parking garage, townhomes with a private or attached garage, visual check on Esri aerials (Google Maps Static API 403). This section records the first two corridor properties that cleared the filter; the inventory is still being expanded.

1. **Haven Lake Highlands** — 7077 Watercrest Parkway, Dallas 75231 (built 2014; about 200 units / 4 stories, Lake Highlands Town Center)  
   - Official floor plans: B1 2/1, 766 sf, Total Monthly Leasing Price from $1,811 (base $1,712). Official 2/2 plans were listed but not priced this pass. Official granite counters (color not confirmed).  
   - Parking type: parking garage (visually confirmed on Esri aerial; official amenities list a controlled-access parking garage).  
   - Sources: [official floor plans](https://www.havenlakehighlands.com/floorplans), [amenities](https://www.havenlakehighlands.com/amenities).  
   - Commute: ~21 min est. from 11.8 mi straight-line.

2. **75 West** — 7927 Forest Lane, Dallas 75230 (built 2000; apartments and townhomes)  
   - Official townhomes with a two-car garage: TH2.1 2/2, 1,109 sf, from $1,876; TH2.2 1,208 sf from $1,881; TH2.3 1,439 sf from $1,948. Official granite counters (color not confirmed).  
   - Parking type: private two-car garage on the townhome plans (visually confirmed). Apartment 2BRs are also under the cap but do not have a community structured garage (official individual/covered garage on select; aerial shows surface lots).  
   - Source: [official available units](https://www.live75west.com/availableunits), [amenities](https://www.live75west.com/amenities).  
   - Commute: ~17 min est. from 9.9 mi straight-line.

### Corridor notes so far (not added)
Garage mid-rises that are over $2,100 on official/current 2BR asks: Mirasol Park Lane (8110 Park Ln; official garage; 2BR well over), Camden Henderson (2BR from about $2,479; rentable private garages), Camden Greenville (2BR townhomes from about $2,579; underground garage), Modena on Walnut Hill (2BR from about $2,110). Garden/covered-lot communities under the cap (The Trellis, Paxton at Lake Highlands, and many 75243/75238 garden properties) failed the community-garage rule.

### Notes
- No property contact, applications, or payments from this pass.

## 2026-11-13 night (America/Chicago) — Luxia Midtown Park and MAA Cathedral Arts

Added two slightly-over-cap 2BR apartments with visually confirmed community parking garages, at your request.

1. **Luxia Midtown Park** — 8107 Manderville Lane, Dallas 75231 (built 2021; about 307 units / 5 stories)  
   - Official floor plans (evening re-check): B1 2/2, 1,094–1,119 sf, Total Monthly Leasing Price $2,143 (base $2,078, 13-month). Official totals include mandatory monthly fees. B2 starts at a $2,220 total.  
   - Official granite counters (color not confirmed).  
   - Parking type: parking garage (visually confirmed on Esri aerial; official amenities list a parking garage).  
   - Sources: [official floor plans](https://www.luxiamidtownpark.com/floorplans), [amenities](https://www.luxiamidtownpark.com/amenities).  
   - Commute: ~17 min est. from 9.9 mi straight-line to Tower 909. About 0.33 mi from The Sevens.

2. **MAA Cathedral Arts** — 5088 Ross Ave, Dallas 75206 (built 2024; about 386 units / 5 stories)  
   - Official available apartments (evening re-check): 2BR from $2,128 (B1 1,011 sf, unit 1435, Feb 6, 2027). Unit 2402 from $2,173 available Nov 14, 2026. Advertised rent is not all-in; official required monthly fees are $18 + $55 + $21 ($94), so all-in for the $2,128 unit is about $2,222.  
   - Official granite counters (color not confirmed).  
   - Parking type: parking garage (visually confirmed on Esri aerial; official community perks list a multi-level parking garage). Reserved parking starts at $75/mo.  
   - Source: [official community page](https://www.maac.com/texas/dallas/maa-cathedral-arts/).  
   - Commute: ~18 min est. from 10.3 mi straight-line. About 0.85 mi from Gatsby on Ross.

### Notes
- Both are slightly over the $2,100 cap and were added with approval.
- No property contact, applications, or payments from this pass.

## 2026-11-13 night (America/Chicago) — visual garage re-check

Built an internal candidate list of 2+ bedroom apartments and townhomes under $2,100 across Ross, Bennett, Moser, Henderson, Greenville, White Rock Lake, and Midtown/The Sevens, then checked each one on Esri World Imagery aerials (Google Maps Static API returned 403 without a key). Apartments needed a visible community / structured / podium / wrap parking garage; townhomes could pass with a private or attached garage. The scored candidate list and Esri aerials were kept as an internal working file, not published on the map.

### Added (1)
1. **The Nash** — 8213 Meadow Rd, Dallas 75231 (apartments and some townhomes; Phase I 2018, Phase II Spring 2023)  
   - RentCafe 2BR from $1,900 (1,051–1,107 sf) and $1,965 (1,183 sf available now).  
   - Official granite and quartz counters (color not confirmed).  
   - Parking type: official gated / resident parking garage (visually confirmed on Esri aerial). Reserved garage $150/mo and reserved covered $50/mo per the resident-access page.  
   - Sources: [official floor plans](https://www.thenashapt.com/floor-plans), [amenities](https://www.thenashapt.com/amenities), [RentCafe](https://www.rentcafe.com/apartments/tx/dallas/the-nash0/default.aspx).  
   - Commute: ~18 min est. from 10.1 mi straight-line to Tower 909. About 0.12 mi from The Sevens.

### Existing cards updated
- **Gatsby on Ross** — parking garage (visually confirmed). Esri aerial shows a mid-rise wrap/podium with a structured parking deck. Official site still does not itemize parking.
- **Magnolia at Lakewood** — not a community parking garage (visually confirmed). Esri aerial shows parking courts along the walk-up buildings; official amenities are gated parking courts and reservable private garages. Card was updated, not removed.

### Reviewed / not added after the imagery pass
Close mid-rises that visually have a parking garage but are over $2,100 on official/current 2BR asks: The Lookout (deck parking clearly visible; official from $2,296), MAA Cathedral Arts (from ~$2,128), Larq Henderson (from ~$2,355), The Barton (from $2,485; a stale aggregator had $1,995), Luxia Midtown Park (official total monthly $2,132).
- **Domain at Midtown Park** — official 2BR totals from $1,865 are under the cap, but the official FAQ lists free open parking and paid carports, and the aerial shows surface lots at Domain; the large podium garage in the same frame appears to be neighboring Luxia.
- **Everra Midtown Park**, **Winsted at White Rock**, and **Residences at White Rock Lake** — under $2,100, but aerials show surface/covered lots, not a community parking garage.
- **Fair Oaks Townhomes** and the Casa Linda duplexes pass as townhomes with private/attached garages but were left off on quality/age.

### Notes
- Google Maps satellite tiles could not be fetched (Static API 403). Verdicts use Esri World Imagery aerials reviewed this pass.
- No property contact, applications, or payments from this pass.

## 2026-11-13 parking-rule re-audit (America/Chicago) — Ross / Bennett / Moser / Henderson / Greenville / White Rock

Re-ran tonight’s area searches after the parking rule was corrected: apartments qualify only with a community / shared parking garage; townhomes qualify with a private or attached garage. Also 2+ bedrooms, under $2,100, newer/quality preferred. Existing pins were audited, not removed. No new pin was added.

### Audit of existing cards (not removed)
Apartments that lack a confirmed community parking garage:
- **Magnolia at Lakewood** (apartment) — official amenities list gated parking courts and reservable private garages, not a community parking garage.

Apartments whose community garage is not confirmed on the official site:
- **Gatsby on Ross** (apartment) — official amenities and FAQ pages do not itemize parking. UMoveFree lists a community parking garage with assigned parking at $50; Sunny describes a garage lot, unassigned. Left on the map; confirm the garage type with leasing.

Apartments with a confirmed community parking garage: The Academic (official 6-level garage), 4600 Ross (official controlled-access garage parking), Camden Belmont (official gated parking garage), Magnolia Galleria (official gated parking garage), The Sevens (official parking garage), The Mark at Midtown (official gate-controlled parking garage).

Townhomes that already fit the private/attached-garage rule: Eastlake Residences (attached garages on select homes), Reserve at White Rock (private garages on select / townhome plans, plus a floor-level parking garage), Elysian Heights (two-car private garages).

### Re-search — reviewed / not added
No newly qualifying 2BR under $2,100 was found in Ross Ave (around Gatsby), Bennett Ave, Moser Ave, Henderson Ave, Greenville Ave, or around White Rock Lake (Lakewood, Casa Linda, East Lake Highlands, Garland Rd).
- **Ross + Peak** (4302 Ross Ave, near Gatsby) — official/community parking garage, but official 2BR starts about $2,169.
- **MAA Cathedral Arts** (5088 Ross Ave) — official multi-level parking garage, but official 2BR starts about $2,128.
- **Bell Knox District** (3030 Hester Ave, near Henderson/Knox) — garage parking with elevator access, but 2BR asks start well over $2,100.
- Townhomes already reviewed as over $2,100 remain over: Guest House on Bennett, 2018 Moser Townhomes, The Collection Townhomes, The Moser (asks $2,100 and $2,452 — $2,100 is not under the cap), Camden Henderson, N Henderson townhomes, Camden Greenville townhomes, Alexan / Ele Lower Greenville, Magnolia on Matilda, Lakewood Flats townhomes (attached garages, from about $2,825).
- **Winsted at White Rock** — some 2BR and townhome asks can be under $2,100, but official amenities list covered parking only (no confirmed community parking garage and no confirmed private/attached townhome garage).
- **Fair Oaks Townhomes** and older one-off Lakewood/Casa Linda listings were left off on quality/age or because they sit outside these search streets.

### Notes
- No property contact, applications, or payments from this pass.

## 2026-11-13 late evening (America/Chicago) — The Sevens and Midtown Park

Added **The Sevens** (requested) plus one nearby orange L listing. Nearby filter: 2+ bedrooms, under $2,100, apartments only with a community / shared parking garage, townhomes allowed with a private or attached garage. Public pet lines state published policy only, plus “Assistance-animal accommodations handled separately.”

### Added (2)

1. **The Sevens** — 7777 Manderville Lane, Dallas 75231 (apartments, new construction completed 2024; official site markets it as brand new)  
   - Added regardless of price and parking, as requested. This is the Fairfield / sevensapts.com community in Vickery Meadow / Midtown Park (marketed as Preston Hollow). No other Dallas “Sevens” community was found.  
   - Official 2BR: B1 Essential Living 1,064 sf $2,095–$2,610; B2 1,139 sf $2,343–$2,919; B5D 1,328 sf $2,485–$2,536.  
   - Counters: official polished quartz (Charcoal or Haze packages); color not confirmed, white not confirmed.  
   - Parking type: official amenities list a parking garage (community parking garage). Reserved-space fees were not itemized on official floor-plan/amenities pages.  
   - Sources: [official floor plans](https://www.sevensapts.com/tx/dallas/floorplans), [amenities](https://www.sevensapts.com/tx/dallas/amenities), [gallery](https://www.sevensapts.com/tx/dallas/photogallery).  
   - Commute: ~17 min est. from 9.9 mi straight-line to Tower 909.

2. **The Mark at Midtown** — 10550 N Central Expy, Dallas 75231 (apartments, built 2017)  
   - About 0.30 mi from The Sevens. Official B1 2/2, 1,069–1,082 sf, from $1,930, 4 available. B2 from $2,211 is over $2,100.  
   - Counters: official white quartz (confirmed).  
   - Parking type: official FAQ describes a gate-controlled parking garage with reserved parking inside the garage (community parking garage). A parking fee was not itemized on official FAQ/amenities pages. Official leasing-offers page showed no current specials.  
   - Sources: [official floor plans](https://www.themarkdallas.com/floorplans), [amenities](https://www.themarkdallas.com/amenities), [FAQ](https://www.themarkdallas.com/faq), [gallery](https://www.themarkdallas.com/photogallery).  
   - Commute: ~17 min est. from 9.7 mi straight-line to Tower 909.

### Reviewed / not added (within about 1–1.5 miles)
- **Luxia Midtown Park** (8107 Manderville Lane, 0.33 mi) — official parking garage, official granite counters. Official floor plans show B1/B4 base rent $2,067 but a total monthly leasing price of $2,132 including mandatory fees, which is over $2,100, so it was not added.
- **Everra Midtown Park** (8250 Meadow Rd, 0.08 mi) — 2BR official asks from about $1,927–$2,085 can be under $2,100, but official amenities list covered parking and breezeway garages, not a community parking garage. Apartment, so it fails the garage rule.
- **Fair Oaks Townhomes / Fair Oaks Manor** (7474 Fair Oaks Ave, 1.02 mi) — townhomes/condos with attached one-car garages and granite counters, MLS asks about $1,475–$1,695. Skipped on quality/age (1986, 14-unit independently managed product, individual MLS listings; pet notes conflict across sources).
- **Legacy Midtown Park** (8240 Manderville Lane, 0.43 mi) — community parking garage, but it is a senior-living community and was not treated as a standard 2BR apartment/townhome match.

### Notes
- Coordinates are Nominatim results for the published street addresses, Nov 13, 2026.
- No property contact, applications, or payments from this pass.

## 2026-11-13 evening (America/Chicago) — Ross / Bennett / Moser / Henderson / Greenville

Added four orange L listings from a search of Ross Ave, Bennett Ave, Moser Ave, Henderson Ave, and Greenville Ave. Filter: 2+ bedrooms, under $2,100, garage parking only (parking garage, structured/covered garage, or attached/private garage). Public pet lines state published policy only, plus “Assistance-animal accommodations handled separately.”

### Added (4)

1. **Gatsby on Ross** — 4001 Ross Ave, Dallas 75204 (apartments, built 2018)  
   - Official 2BR under $2,100: B2 1,112 sf from $1,899 (incl. #550 now); B2a 1,295 sf $2,049 now; B1 1,010 sf $1,656 on Jan 21, 2027. B4 from $2,235 is over the cap.  
   - Counters: official granite or quartz; color not confirmed this pass.  
   - Parking: community parking garage / garage lot (assigned parking listed at $50 on UMoveFree). Official amenities/FAQ pages do not itemize parking — confirm type and fee.  
   - Aggregator special: up to 4 weeks free on select vacants, not itemized on official floor-plan/FAQ pages.  
   - Sources: [official floor plans](https://www.gatsbyonross.com/floorplans), [gallery](https://www.gatsbyonross.com/photogallery).  
   - Commute: ~17 min est. from 10.0 mi straight-line to Tower 909.

2. **The Academic** — 3700 Ross Ave, Dallas 75204 (apartments, completed about 2021)  
   - Official 2BR under $2,100: 1,072 sf $2,072–$2,083; 1,108 sf APT 266 $2,092. Official 6-level parking garage; resident parking complimentary, reserved for a fee.  
   - Official granite; official kitchen photo shows speckled gray granite, not solid white. Official special: up to 6 weeks free when you look and lease the same day (eligibility unconfirmed).  
   - Sources: [official apartments](https://theacademicdallas.com/apartments/), [amenities](https://theacademicdallas.com/amenities/).  
   - Commute: ~17 min est. from 9.9 mi straight-line to Tower 909.

3. **4600 Ross** — 4600 Ross Ave, Dallas 75204 (apartments, built 2019)  
   - Official B1 2/2, 1,073–1,097 sf, from $2,013 (4 available). B2 and 3BR townhomes are over $2,100.  
   - Official quartz (color not confirmed). Official controlled-access garage parking; private attached garages on select homes (not verified on the in-budget B1 rows).  
   - Sources: [official floor plans](https://www.4600ross.com/floorplans), [FAQ](https://www.4600ross.com/faq).  
   - Commute: ~18 min est. from 10.2 mi straight-line to Tower 909.

4. **Camden Belmont** — 2500 Bennett Ave, Dallas 75206 (apartments and townhomes, built 2009)  
   - Official Bleaker 2, 2/2, 1,081 sf, from $2,029–$2,039. Larger 2BR plans and the attached-garage townhomes were over $2,100.  
   - Counters vary (renovated gray quartz; some Bleaker 2 rows list black or cream granite). Official gated parking garage; optional private/detached garages.  
   - Sources: [official available apartments](https://www.camdenliving.com/apartments/dallas-tx/camden-belmont/available-apartments).  
   - Commute: ~17 min est. from 9.6 mi straight-line to Tower 909.

### Reviewed / not added
- **Guest House / Townhomes on Bennett** (1500 Bennett Ave) — attached two-car garage and Arctic/white quartz, but current asks are about $2,700–$2,950 / $2,800, over $2,100.
- **2018 Moser Townhomes** — attached private two-car garages, but current 2BR asks are about $3,969–$4,687.
- **The Moser** (2103 Moser Ave) — garaged parking; listed 2BR asks $2,100 and $2,452. $2,100 is not under the cap.
- **Apartments at M-Streets** (1925 Moser) — already mapped; surface-lot parking only, so it fails the garage filter.
- **The Collection Townhomes** (Moser Ave) — attached two-car garages and quartz, but 2BR asks about $2,650–$3,754.
- **Camden Henderson** (5222 Belmont, on Henderson) — rentable private garages and quartz, but official/current 2BR rows start about $2,509–$2,579, over $2,100.
- **N Henderson townhomes** (145 / 312 N Henderson and similar) — attached two-car garages, but asks about $2,999–$3,750.
- **Alexan Lower Greenville** — gated parking garage and townhomes, but 2BR/TH asks from about $3,277–$3,926.
- **Ele Lower Greenville** — community parking garage, but 2BR plans start about $2,845.
- **Magnolia on Matilda** — private/detached garages, but current 2BR asks about $2,465–$2,599.
- **The Courtyards at Lower Greenville** — already mapped; parking lot only, and the 2BR is 651 sf.
- Already-mapped nearby L pins were left in place (Macallan on Ross, ICON at Ross, Manchester State Thomas, Cityplace Heights, Park View on Cole). 111 S Henderson remains on the townhome layer.

### White Rock Lake search (same garage + ≤$2,099 filter)
No new pin was added around White Rock Lake, Lakewood, Casa Linda, East Lake Highlands, or Garland Rd. Already-mapped properties were not duplicated.
- **Reserve at White Rock** (already mapped) — official amenities list a floor-level parking garage and private garages on select homes (typical of the townhome plans). The existing card was updated with that parking note only.
- **Eastlake Residences** and **Magnolia at Lakewood** are already mapped (Eastlake: attached garages on select homes; Magnolia at Lakewood: reservable private garages / gated parking courts).
- **Winsted at White Rock** (2210 Winsted Dr) — 2BR asks can be under $2,100, but official amenities list covered parking, not a parking garage.
- **Residences at White Rock Lake** (9332 Beck Ave, built 1970) — assigned parking, no documented garage; older garden product.
- **9428 Forest Hills Blvd** — 1951 2/1 duplex with an attached one-car garage at $1,600; skipped on quality/layout (one bath, 1950s duplex).
- **Camden Greenville townhomes** — underground/attached garages, but official 2BR/TH starting asks are about $2,389+.


### Notes
- Coordinates are Nominatim results for the published street addresses, Nov 13, 2026.
- No property contact, applications, or payments from this pass.

## 2026-11-13 (America/Chicago)

Added five orange L listings at Trentin’s request (Eastlake Residences, Magnolia at Lakewood, Magnolia Galleria, Reserve at White Rock, and Elysian Heights). These asks are mostly above the older ≤$2,100 L-layer cap; the layer legend text was left unchanged. Prices, specials, and photos were re-checked Nov 13, 2026. Public pet lines state published policy only, plus “Assistance-animal accommodations handled separately.”

### Added (5)

1. **Eastlake Residences** — 10030 Garland Rd, Dallas 75218 (townhomes, built 2023)  
   - Official B1 2/2, 1,294 sf, from $2,299 with 5 units. Unit rows: #0203 $2,299 (ready Nov 4); #2203 $2,399 (ready since June 5, 2026); later B1 rows $2,599 in December and January.  
   - Apartment List/Zillow advertise 6 weeks free on select terms; official unit rows only say Call for Specials, so a ~$2,034 net-effective figure is not treated as confirmed.  
   - Quartz counters; official gallery kitchens show white quartz, but the color name is not published.  
   - Pets: max 2; official fees $300 + $300 deposit + $20/mo; breed restrictions; no weight limit stated on the amenities page. Assistance-animal accommodations handled separately.  
   - Sources: [official floor plans](https://eastlakeresidences.com/floorplan/), [gallery](https://eastlakeresidences.com/gallery/).  
   - Commute: ~25 min est. from 14.1 mi straight-line to Tower 909.

2. **Magnolia at Lakewood** — 2175 Tucker St, Dallas 75214 (apartment, not a townhome; built 2017)  
   - Apartment List: two 2BR units at $2,357 and $3,379 (higher unit previously $3,540). Official site does not list unit rents. No official special found.  
   - Official granite counters; gallery kitchens show speckled gray granite — white counters are not confirmed. Near the White Rock Trail.  
   - Pets: max 2; community copy says no breed or weight restrictions; fees not published on the pages checked. Assistance-animal accommodations handled separately.  
   - Sources: [official site](https://www.liveatmagnolia.com/homes/tx/dallas/magnolia-at-lakewood/), [Apartment List](https://www.apartmentlist.com/tx/dallas/magnolia-at-lakewood).  
   - Commute: ~22 min est. from 12.4 mi straight-line to Tower 909.

3. **Magnolia Galleria** — 13701 Montfort Dr, Dallas 75240 (apartments, built 2023, 171 units)  
   - Apartment List: six 2BR units from $2,250–$2,499, each cut from a higher prior ask ($2,405–$2,710). Official special: up to 12 weeks free on select apartments, terms apply; 2BR eligibility unconfirmed, so a ~$1,731 net-effective figure is not treated as confirmed.  
   - Official granite counters; gallery kitchens show speckled light granite — white counters are not confirmed.  
   - Pets: pet friendly, max 2; community copy says no breed or weight restrictions; fees not published on the pages checked. Assistance-animal accommodations handled separately.  
   - Sources: [official site](https://www.liveatmagnolia.com/homes/tx/dallas/magnolia-galleria/), [Apartment List](https://www.apartmentlist.com/tx/dallas/magnolia-galleria).  
   - Commute: ~15 min est. from 8.4 mi straight-line to Tower 909.

4. **Reserve at White Rock** — 9215 Garland Rd, Dallas 75218 (townhomes and apartments, built 1999)  
   - Official B2 TH 2/2.5, 1,432 sf, from $2,174. B3 2/2 1,303 sf from $2,043 is not labeled as a townhome on the official floor-plan page. B1 TH had no price shown.  
   - Granite counters on select homes (not white). No official concession itemized. Official gallery photos were not reused this pass (no safely verified image URL).  
   - Pets: official amenities, max 2, $35/mo and $300 deposit, listed breed restrictions, no weight limit stated. Assistance-animal accommodations handled separately.  
   - Sources: [official floor plans](https://www.reserveatwhiterock.com/floorplans), [amenities](https://www.reserveatwhiterock.com/amenities), [gallery](https://www.reserveatwhiterock.com/photogallery).  
   - Commute: ~24 min est. from 13.5 mi straight-line to Tower 909.

5. **Elysian Heights** — 1518 N Carroll Ave, Dallas 75204 (20 townhomes, built 2019)  
   - Labeled as a negotiation target with a $2,199 goal. Unit-level ask $2,299 (Apartment List; RentCafe unit 101 available Dec 18; Sunny the same day). Official floor-plan start is still $2,399. No official concession listed Nov 13.  
   - Official amenities confirm Arctic White quartz (white counters confirmed in writing). Two-car private garages. Official gallery photos were not reused this pass (no safely verified image URL).  
   - Pets: Apartments.com policy, max 2, 25 lb limit, $500 deposit and $50/mo, breed restrictions. Assistance-animal accommodations handled separately.  
   - Sources: [official floor plans](https://www.elysianheightsapts.com/floorplans), [amenities](https://www.elysianheightsapts.com/amenities), [gallery](https://www.elysianheightsapts.com/photogallery).  
   - Commute: ~18 min est. from 10.2 mi straight-line to Tower 909.

### Notes
- Coordinates are Nominatim results for the published street addresses, Nov 13, 2026.
- No property contact, applications, or payments from this pass.

## 2026-11-12 (America/Chicago)

No housing card was added. One walk-in gym was added. No supplement store was added. Nothing already on the map was removed.

### Added — gyms (1)

1. **Hidden Gym North Dallas** — 17390 Preston Rd Ste 360, Dallas 75252. Pin 32.9896793, -96.8014343 is OpenStreetMap way/323051959. Nominatim and Esri reverse geocodes of that point both name 17390 Preston Road, Dallas 75252. OSM names the way La Hacienda Ranch, a restaurant at the same street address; the gym page puts suite 360 there. The Census interpolation for 17390 reverse-geocodes to 17372–17378 Preston Road and was not used. Esri’s suite candidate reverse-geocodes to 17390 Preston Rd Ste 255 (Wallpapers Galore), the same street address and a different suite, and was not used. The North Dallas page lists competition-grade powerlifting equipment, competition-grade strongman equipment, a strength floor, a full cardio section, functional turf, sleds, a private classroom/posing room, showers, and day-use lockers. That page lists hours Mon–Fri 5am–10pm and Sat–Sun 5am–8pm, and lists 5am key fob access. The guest-pass page, which includes this club, names Arsenal Strength, Hammer Strength, and Prime in the weight room. This is an existing North Dallas strength gym, not a new-opening claim and not a big-box chain. Sources: [North Dallas page](https://join.hiddengym.net/northdallas/), [guest pass](https://join.hiddengym.net/guest-pass/).

### Reviewed / not added — housing

No new orange L card. Checked Nov 12, 2026. Unit rows were compared with the 2BR, ≥1,100 sq ft, ≤$2,100 cap. Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs, and 2403 N Washington #337. January 2027 availability was not assumed. This pass looked hardest at Addison, Grapevine, and Coppell, which the Nov 7 and Nov 10 passes covered least.

- **Allegro** (15750 Spectrum Dr, Addison). Official 2BR page on Nov 12 shows B3, 1,266 sq ft, 3 available, base rent starting from $1,840.56 on a 15-month term, with no unit number and no move-in date on that row. The same page says base rent is not the total monthly leasing price and that fixed mandatory fees are extra; those fees are not itemized there. 2B5, 1,223 sq ft, starts from $1,915.56 and is marked available Jan 22, 2027, again as a starting rent rather than a unit row. C-plan rows with studies start above $2,400. Amenities copy says a rooftop pool with skyline views and that private garages and attached garages exist in select apartments. Phase 1 garage spaces are $35–$125. None of that is tied to the in-budget B3 or 2B5 rows. Apartments.com the same day shows B3 units at $1,804–$1,854 with “Now” or month/day dates and no year. Walk Score on Apartments.com is 68, Somewhat Walkable. Dogs are allowed, limit 2, $20/mo and a $500 one-time fee; weight and breed limits are not on those pages. Built 2008, about 393 units, 5 stories. That is a conventional mid-rise with a community rooftop, not a documented loft or a skyline townhome with a private garage inside the cap.
- **Camden Addison** F plan is 2BR, 1,220 sq ft, starting $2,139, with an attached private garage. The starting price is over the cap.
- **Waterford Court** (14700 Marsh Ln, Addison) 2BR plans with attached garages start at $2,500–$2,599.
- **MAA Addison Circle** unit rows at ≥1,100 sq ft that are at or under $2,100 are ordinary traditional plans (for example 1,182 sq ft at $2,055). The page rating shown there is 2.3. No loft, skyline, or attached-garage unit inside the cap was documented.
- **1949 Shorewood Dr, Grapevine** (Shorewood Park Estates). Public listings disagree: one says $1,795 and one says $1,895 after a cut from $1,995. Size is 1,270 sq ft, 2BR/1.5BA, built 1973. The description says a two-car garage; the property details say 1 garage space. Available date shown is Sept 2, 2026. January 2027 is not confirmed. Interior photos were not available as official property images in this pass, so it does not clear the photo bar that kept Shorewood Park off on Nov 7.
- **1505 Bellaire Dr, Grapevine** is 989 sq ft with a carport. **239 W Peach St** is 1,080 sq ft and the listing says no pets.
- **Coppell townhome rows on Samuel Blvd.** 222 Samuel Blvd Unit L3 is 1,037 sq ft. 214 and 216 Samuel Blvd are marked check back soon for availability. 214 says one small pet. None is a documented attached-garage unit with a current January 2027 date.
- **South Side on Lamar** 2BR rows checked Nov 9–12 start at $2,237. **American Beauty Mill Lofts** available rows on the official page are loft/1-bath plans, not 2BR. **Skyline Trinity** and **Magnolia Station Lofts II** are already pinned.
- Nov 7 and Nov 10 rejects were left off. No material price or photo change cleared both the cap and the quality bar.

### Reviewed / not added — gyms and supplements

- **Hidden Gym Richardson**, 235 N. Central Expressway, was not pinned. The join page prints ZIP 75080 and hiddengym.net prints 75023 for the same street. Two OpenStreetMap ways for that query reverse-geocode to 215 and 270 N Central Expressway. Esri’s point for 235 N Central Expressway reverse-geocodes in Nominatim to 235 Custer Road, and Esri’s own reverse names a different fitness POI (“30033 Monster Bodybuil”) at 235 N Central Expy. No checked point reverse-geocodes cleanly to Hidden Gym at 235 N Central Expressway.
- **Hidden Gym Allen** is outside the mapped cities. The join page also prints ZIP 70052 on the Allen line.
- **Absolute Recomp Las Colinas**, 2000 Market Pl Blvd Suite 150, Irving 75063, is still open on its own page. Esri has a fitness POI named Absolute Recomp at 2000 Market Place Blvd. Nominatim reverse of that POI point names 1900 Market Place Boulevard. The Census point for 2000 Marketplace Blvd reverse-geocodes to 2010. The Nov 10 geocode rejection is unchanged.
- **The Yard Gym** (5100 Belt Line Rd Suite 716, Addison) is a coached group-training gym (RIG and TURF sessions), not a walk-in strength floor.
- **North Dallas Strength** publishes two addresses, 17822 Davenport Rd and 5999 Summerside Dr Suite 108. The pages reviewed do not describe a walk-in powerlifting floor.
- **Strong Fitness & Performance** (4207 Simonton Rd, Farmers Branch) offers an adult open-gym membership and names Eleiko, Rogue, Westside Barbell, and strongman equipment. The same site is a ninja and kids facility with birthday parties and open play. It was not added as a dedicated strength gym.
- **Redefined / Redeemed Physique** (1000 N Belt Line Rd Suite 109, Irving) appears on an Eminent retailer list. An Instagram post says “coming soon” and names Evogen, VMI, Eminent, and D-Fine8. A booking page describes massage, posing, and coaching, not a current multi-brand pre-workout catalog.
- **JSN Sports Nutrition** (4740 Gretna St, Dallas) is listed by directories as a supplement shop. Hours disagree across those directories. No first-party catalog naming current legal pre-workout products was found. One directory also says the shop stocks SARMs, which is not evidence of the legal OTC selection used for the mapped shops.
- **AlbertFit** lists its own Betagem and Crank pre-workouts, with Betagem and Crank EVO3 marked out of stock. The site gives hours and “Dallas, TX 75248” without a street. A MapQuest point says 1250 Hunt St, Richardson 75082. The address is not corroborated, and the visible selection is one house brand rather than a current multi-brand hardcore wall.
- **Natural Affects** uses a PMB address on R. L. Thornton and sells its own BCAA and pre-workout flavors online. It is not a verified retail floor.
- **HercSupps of Melissa** is outside the mapped cities. The Plano page still says “Opening Summer 2026.”
- GNC, Vitamin Shoppe, and Total Nutrition locations were left off. Already mapped shops were left in place, including Bemoxie Dallas and Mesquite, HercSupps Plano and Richardson, Alpha Fuel, Ultimate Sports Nutrition, 5 Star Nutrition, and Luxx Sports Nutrition.

### Dedup

Orange L, Grapevine, budget, apartment, townhome, and garage-townhome pins were left unchanged. Precision Fitness at 17370 Preston Rd stays a separate pin from Hidden Gym at 17390. Metroflex Plano and both Absolute Recomp pins stay as they were. No landlord, gym, or store was contacted.

## 2026-11-10 (America/Chicago)

No housing card was added. Three walk-in gyms and one supplement store were added. Nothing already on the map was removed.

### Added — gyms (3)

1. **Metroflex Gym Plano** — 2701 Dobie Dr Suite 200, Plano 75074. Pin 33.0340308, -96.6979356 is OpenStreetMap building way/650352841. Reverse geocode of that point names 2701 Dobie Drive. An Esri point about 20 m east also reverse-geocodes to 2701. The Census interpolation reverse-geocodes to 1108 Dobie Drive and was not used. Official about page lists power bars, specialty bars, deadlift and squat bars, deadlift platforms, EliteFTS power racks, bodybuilding machines, conditioning equipment, and strongman implements. The homepage says the gym is open 24/7. This is a hardcore strength gym in Plano, not a new-opening claim and not another big-box chain pin. Sources: [metroflexplano.com](https://www.metroflexplano.com/), [about](https://www.metroflexplano.com/about-us).

2. **Absolute Recomp Lewisville** — 719 Hebron Pkwy, Lewisville 75057. Pin 33.0114562, -96.9723707 is OpenStreetMap retail building way/738366354, tagged house number 719. Reverse geocode of that point names 719 Hebron Parkway. The Esri point reverse-geocodes to Joann at 715 Hebron Parkway, and the Census point reverse-geocodes to 751 Hebron Parkway. Those two were not used. The Lewisville page says the gym is staffed 24/7 and describes strength machines, cardio equipment, dedicated men’s and women’s saunas, a posing room, and locker rooms. The same page says the retail area has supplements, but it does not name brands, so this is a gym pin only. Not a claimed new opening. Source: [Lewisville page](https://absoluterecompgyms.com/lewisville-tx/).

3. **Absolute Recomp Frisco** — 2930 Preston Rd Suite 800, Frisco 75034. Pin 33.1027663, -96.8024267 is OpenStreetMap way/1008192673. Reverse geocode names 2930 Preston Road, Frisco. Esri’s point for that address is about 9 m away and reverse-geocodes to the same street address. The Domino’s node at 2930 Preston was not used. OpenStreetMap tags this way with ZIP 75024; the gym page says 75034. The house number and street match. The Frisco page says the gym is staffed 24/7 and names incline treadmills, stair climbers, bikes, rowers, wood saunas, a posing room, and locker rooms. Supplement brands in the retail area are not named, so this is a gym pin only. Not a claimed new opening. Source: [Frisco page](https://absoluterecompgyms.com/frisco-tx/).

### Added — supplement stores (1)

1. **Bemoxie Supplements (Mesquite)** — 3330 N Galloway Ave Suite 317, Mesquite 75150. Pin 32.8103995, -96.6110285 is OpenStreetMap way/419334850. Reverse geocode names 3330 North Galloway Avenue. The Census point is a few meters away and also reverse-geocodes to 3330. The Esri point reverse-geocodes to North Town East Boulevard without the house number and was not used. The homepage and the catalog footer both list this Mesquite address next to the Dallas store at 8076 Ferguson Rd, which is already pinned. This is the second storefront, not a claimed new opening. Catalog and homepage products checked Nov 10, 2026 include SoCal Supps Wild Fire, Demolish Pre Workout, Dark Labs Crack Gold, Blackstone Labs Halo Elite, Enlightened Solutions Lucid (described there as an extreme high-stimulant pre-workout), and Scary Hours (eria jarensis, synephrine HCl, alpha-yohimbine). Protein products are on the same catalog (including PEScience and Barebells). Store shelf prices and hours are not listed, so the card says “Not listed.” Nearest mapped listing is 8.6 mi straight-line to 6202 Goliad Ave. Nearest yellow hub is 14.0 mi straight-line to CityLine. Those are straight-line figures, not walk or drive times. Source: [bemoxiesupplements.com](https://www.bemoxiesupplements.com/), [catalog](https://www.bemoxiesupplements.com/collections/all).

### Reviewed / not added — housing

No new orange L card. Unit rows were compared with the 2BR, ≥1,100 sq ft, ≤$2,100 cap. Quality was compared with Maple District Lofts, The Griffin, 4539 Cedar Springs, and 2403 N Washington #337. January 2027 availability was not assumed.

- **Cayman Las Colinas** (1071 Lake Carolyn Pkwy, same road as Tower 909). Official floor plans on Nov 10 still show B3 at 1,101 sq ft from $2,055 and fully occupied, B2 at 1,099 sq ft from $2,138, and townhomes from $2,924. RentCafe unit rows the same day show 2BR from $2,199, including B4 unit CLC1025 at $2,494 on Jan 7, 2027. Apartments.com shows B3 unit CLC4056 at $2,442. No 2BR row is both ≥1,100 sq ft and ≤$2,100.
- **Crest at Las Colinas Station** (871 Lake Carolyn Pkwy). HotPads 2BR rows at ≥1,140 sq ft start at $2,108, and several dates on that page are already past. ForRent unit rows are dated 2025. Rentable says the property is not currently leasing. No corroborated unit under the cap.
- **Walnut Hill Las Colinas** (3503 W Walnut Hill Ln). Built 2002, about 375 conventional apartments. Official unit row: B2 #3087, 1,109 sq ft, from $1,890 on a 17-month term, available Nov 29, 2026, with wood-style flooring listed and no attached garage on that row. B2 #1087, same size, one-car attached garage, is $2,140 on Jan 17, 2027. Amenities copy lists granite, stainless appliances, and 9-ft ceilings. That is a renovated garden community, not a loft or a skyline townhome with a private garage inside the cap.
- **Shiloh Park Townhomes** (3500 E Park Blvd, Plano). Official Lubbock plan is 2BR, 1,150 sq ft, “from $1,800,” and “1 townhome available,” with no unit number or date. HAR lists that 1,150 sq ft plan at $2,142. Rent.com’s available 1,550 and 1,650 sq ft rows are $2,189–$2,439. The $1,800 figure is a starting rent, not a unit row.
- **Lakeside at Coppell**. The 1,122 sq ft 2BR rows start at $2,102. The 1,022 sq ft rows are under the size filter.
- **Town Creek** (Coppell, built 1984) and **Limestone Ranch** (Lewisville, built 2002) have some 2BR rows inside the size and rent filters. Neither has a documented loft, skyline view, or attached private garage, and neither was treated as meeting the finish bar of the selected listings.
- **The Aidan** (Lewisville) 2BR plans top out at 1,050 sq ft. **Fox Hollow** (Lewisville, built 1983) 2BR plans top out at 1,042 sq ft.
- **2276 Fletcher Trail, Plano**. A 2006 townhome listing shows 2BR, 1,469 sq ft, attached 2-car garage, $2,099, pets allowed. Status is Pending and the record was last updated Aug 1, 2026. January 2027 availability is not confirmed.
- **4279 Madera Rd, Irving** is 950 sq ft and the listing says dogs are not allowed. **13906 Montfort Dr** is 1,071 sq ft.
- Nov 7 rejects were left off. No material price or photo change cleared both the cap and the quality bar. Olympus still shows a 1,115 sq ft 2BR at $2,501. Palmer’s 1,107 sq ft plan is still $2,069–$2,128, and the Nov 7 quality rejection is unchanged. St. Marin, District at Cypress Waters, Shorewood Park, Discovery at The Realm, and the other named Nov 7 rejects were not reopened.

### Reviewed / not added — gyms and supplements

- **Absolute Recomp Las Colinas**, 2000 Market Pl Blvd Suite 150, Irving 75063, is open on its own page: staffed 24/7, strength floor, treadmills, stairs, bikes, and dedicated saunas. It was not pinned. The Census point reverse-geocodes to 2010 Market Place Boulevard, the Esri point reverse-geocodes to 1900, and the Nominatim interpolation reverse-geocodes to 2010. No checked point reverse-geocodes to 2000.
- **Battle Axe Barbell**. The official site describes a powerlifting gym in the Garland area with 24/7 member access. The site’s business address is blank. A third-party point for 1494 W Buckingham Rd reverse-geocodes to Whataburger at 1506 W Buckingham Rd, so it was not used.
- **Hybrid Barbells** (650 State Hwy 121 #109, Lewisville) says visits are by appointment only. It is not a walk-in gym.
- **Absolute Recomp retail** at the added gyms was not given a supplement pin. The pages say supplements, including pre-workout, are sold in the gym. They do not name brands.
- **The Vitamin Shoppe East Plano**, 1001 N Central Expy, Plano 75075, is a chain location he already finds insufficient. It is not the same store as the mapped shop at 5930 W Park Blvd.
- **Nutrition Nation Mesquite** (3501 Towne Crossing Blvd #103 on the Eminent retailer list) has a single-brand retailer listing and a Knight Chews stockist line, not a current multi-brand pre-workout catalog.
- **Lockout Supplements** at 344 E Louisiana St, McKinney, is outside the mapped cities.
- Already mapped and left in place: HercSupps Plano and Richardson, Alpha Fuel Nutrition, Ultimate Sports Nutrition Frisco and Frankford, Bemoxie Dallas, 5 Star Nutrition, Luxx Sports Nutrition, GNC, Vitamin Shoppe, and Total Nutrition.

### Dedup

Orange L, Grapevine, budget, apartment, townhome, and garage-townhome pins were left unchanged. Bemoxie Dallas stays the Ferguson Rd pin. The Mesquite card is the second address already named in that Dallas card’s catalog note. Metroflex Plano and both Absolute Recomp pins were not on the gym layer. No landlord, gym, or store was contacted.

## 2026-11-07 (America/Chicago) — Valley Ranch

### Added (3)
1. **Cortland at Valley Ranch** — 8605 N MacArthur Blvd, Irving 75063. Pin 32.9256283, -96.9556973 (Nominatim and reverse geocode both say 8605). DaVinci #3027 is available starting Dec 17, 2026, not “available now”: $2,099 including mandatory flat fees, base $2,022. The DaVinci page itemizes that base to $2,098. Usage utilities are extra. #3014 at $2,184 is over the cap. Model kitchen from cortland.com; gallery linked. January 2027 is not a separate date on #3027.
2. **The Oaks at Valley Ranch** — 9519 E Valley Ranch Pkwy, Irving 75063. One pin for B3 and the B4 townhome. Pin 32.9367798, -96.9457833 is the Nominatim hit for 9519; reverse geocode of that point names 9501 on the same parkway. Unit rows, not the plan summary: B3 #1098-2 $1,869 on Nov 14, 2026; #2101-2 $1,824 on Dec 15, 2026; #701-1 $1,724 on Jan 6, 2027. B4 townhome from $1,949, available Dec 18, 2026. All are 18-month advertised terms. Community fees page lists about $55.50 in monthly charges that are not marked optional, plus usage utilities. Advertised rent is not all-in. Clubhouse photo only.
3. **Heritage at Valley Ranch** — 9805 N MacArthur Blvd, Irving 75063. Pin 32.9364865, -96.9519197 reverse-geocodes to 9805. A second Nominatim point for the same query is 9937 and was not used. Budget unit is B3 #0304, Available Now, starting $1,992. #0301 at $2,242 on Jan 7, 2027 is over the cap. Fees beyond the starting rent are unknown. Model living-room photo from the official site’s image, not unit #0304.

### Not added
- **Shorewood Park Townhomes** (Grapevine) — no new Grapevine pin. No official renovated-interior photos were available to review. Published rents disagree across indexes ($1,695, $1,795, and a HAR plan figure). 1980s exterior marketing is not enough for the quality bar. The Preserve, AMLI Grapevine, Wildwood Creek, Dove Park, Devi, Grant, Anthem, Lexington, District at Cypress Waters, Olympus, St. Marin, and Palmer stay off the map for the reasons in the Nov 7 research pass.

## 2026-11-07 (America/Chicago) — Delante, Las Colinas

### Added (1)
1. **Delante Apartments** — 1001 Lake Carolyn Pkwy, Irving 75039
   - Official floor plans checked Nov 7 2026 (current quote, not a January 2027 guarantee): B6 #505, 1,273 sf, 2/2, $1,810–$1,865 base; L1 #209, 1,322 sf, $1,840; L1 #211, 1,322 sf, $1,920–$1,975 with hardwood. Reserve is shown. Move-in month is not listed.
   - Recurring mandatory non-pet fees are not stated on the official floor-plan or amenities pages. Confirm before leasing. No discount was applied.
   - B6 and L1 text: 2BR/2BA with den, granite counters, stainless appliances. L1 lists a full-size washer/dryer connection; machines are not listed as included. 10-ft ceilings and other finishes are on the amenities list and vary by plan.
   - Amenities page: attached parking garage (community amenity; pricing via leasing), health club, pool, sunken spa, elevators, Zen garden, concierge package lockers. Property claim, not a routed walk: 1 block to DART light rail; 2 blocks from Williams Square and the Urban Center.
   - Dogs on the amenities page: up to 2, 25 lb each, breed restrictions, $30/mo per pet, $450 one-time, $150 deposit. Assistance-animal accommodations are handled separately.
   - Pin: OpenStreetMap building “BridgeStreet at Delante,” house number 1001 (32.8714612, -96.9339302). The HAR point 32.8671, -96.9319 reverse-geocodes to 866 Lake Carolyn Pkwy, about 0.32 mi away, so it was not used.
   - Photo: official gallery is linked. Image files were not available to review, so none is embedded. No MLS or aggregator image.
   - Straight-line to Tower 909 is about 0.18 mi. Drive time was not routed.
   - Sources: [official site](https://www.delanteapartments.com/), [B6](https://www.delanteapartments.com/floorplans/b6), [L1](https://www.delanteapartments.com/floorplans/l1), [amenities](https://www.delanteapartments.com/amenities), [gallery](https://www.delanteapartments.com/photogallery), [HAR](https://www.har.com/delante/apartment_9888A). Apartments.com rents were not used.

### Reviewed / not added
- Olympus — fees too tight for this pass.
- Palmer — quality screen not passed.
- St Marin — no current official price.

## 2026-11-07 (America/Chicago)

### Added (2)
1. **Link at Plano** — 1045 15th Pl, Plano 75074  
   - Filters: 2BR plans 1,100–1,230 sf; B0 #0208 $1,390 avail Jan 10 2027; B4 from ~$1,596–$2,002.  
   - Quality: property gallery shows updated kitchen finishes, herringbone-style flooring, bright interiors; listing notes 12-ft ceilings and exposed-brick accents on select units (loft-adjacent presentation comparable to Maple/Griffin). Pets allowed.  
   - Sources: [Apartments.com](https://www.apartments.com/the-link-at-plano-plano-tx/zyy4npy/), [linkatplano.com](https://linkatplano.com/).  
   - Commute: ~30 min est. from 17.2 mi straight-line to Tower 909 (909 Lake Carolyn Pkwy).

2. **Flatiron District at Austin Ranch** — 6740 Davidson St, The Colony 75056  
   - Filters: select 2/2 units 1,124–1,240 sf with face rent $1,940–$2,044; Jan 12 2027 example Andover #30-724 at $1,964. Official **+$55/mo community fee** (pest/Fetch/valet trash) — face ≤~$2,045 keeps all-in ≤$2,100.  
   - Quality: renovated contemporary interiors (island kitchens, quartz/marble counters, wood-style floors) with strong review volume; same The Colony band as existing Boat House / Cortland pins. Attached garage not verified on these apartment units.  
   - Sources: [Apartments.com](https://www.apartments.com/flatiron-district-at-austin-ranch-the-colony-tx/rlt72v1/), [official FAQ](https://www.flatirondistrictataustinranch.com/apartments/tx/the-colony/faq), brightplace unit inventory (as of Nov 6 2026).  
   - Commute: ~25 min est. from 14.0 mi straight-line to Tower 909.

### Reviewed / not added
- **Discovery at The Realm** (Lewisville) — size/price fit on 2H plans, but Apartments.com rating ~2.4/5 raised maintenance/quality concern vs Trentin’s selected standard; skipped.
- **3025 Bryan St #3E** (Bryan Street Station) and **3102 Kings Rd #3201** (Piazza Siena) — HAR actives in-budget with garage/parking notes, but **no pets** (Lucy); also unclear HOA/maintenance pass-through.
- **Maverick Oak Lawn** — 2BR plans 1,059–1,099 sf (under 1,100).
- **Flatiron townhome plans** — over $2,100 face rent.
- Already-mapped L pins left unchanged (Legacy North, MAA Legacy, Windsor Metro West, Boat House, Cortland One Twenty One, Manchester State Thomas, Cityplace Heights, Park View on Cole, Macallan on Ross, ICON at Ross, Arcadian, Magnolia Station Lofts II, Maple District Lofts, The Griffin, 4539 Cedar Springs, 2403 N Washington #337).

### Method notes
- Hard filters: 2BR, ≥1,100 sf, ≤$2,100/mo (face or documented all-in), Dallas cores + The Colony / Lewisville / Addison / Plano.
- Quality over quantity: photo/finish/layout screen against Maple District Lofts, The Griffin, 4539 Cedar Springs, 2403 N Washington #337.
- No landlord contact, applications, payments, or inquiries.
