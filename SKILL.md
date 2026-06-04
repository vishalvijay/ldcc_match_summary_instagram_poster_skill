# London Desperados Match Summary Instagram Poster Skill

## Purpose
Create a London Desperados Cricket Club (LDCC) match summary poster for Instagram from a Play-Cricket result link, scorecard data, or manually supplied match details.

The poster must be visually consistent with the LDCC Instagram match-summary style: bold, gritty, premium, cricket-focused, and immediately readable on mobile.

## Output
Generate a **single Instagram portrait poster image**.

Required size:
- **4:5 Instagram portrait ratio**
- Recommended canvas: **1080 x 1350 px**

## Visual Style
Use the established LDCC summary poster theme:

- Gritty bold cricket poster aesthetic
- Dark red, black, and gold colour palette
- High-contrast sports graphic look
- Subtle London / urban background texture when useful
- Grunge textures, scratches, smoke, or stadium-light atmosphere
- Strong typographic hierarchy
- Clean enough for Instagram readability
- Premium match-result graphic, not a newspaper scorecard

Do not make the design too text-heavy. Prioritise the result, scores, and key performances.

## Branding Rules

### LDCC Logo
- Use the official LDCC logo (assets/desperados.png).
- Place the LDCC logo at the **top-left corner**.
- Do not write extra explanation like “LDCC logo”. Show only the logo.

### Opponent Logo
- Do **not** invent or assume opponent logos.
- The team-vs-team section should use text only unless the user explicitly provides an opponent logo.

### Sponsors
Add sponsor logos at the bottom:

- Rayyan Groups / Rayyan Restaurant (assets/rayyan.png).
- KodeKloud (assets/kodekloud.png).
- Global Sports Link (assets/globalsports.png).

Rules:
- Use sponsor logos exactly as provided.
- Do not redesign, redraw, recolour, or modify sponsor logos.
- Do **not** invent or assume sponsor logos.
- Place sponsors inside a stylish white sponsor strip/box at the bottom.
- The sponsor strip should match the overall poster design and not look like a plain rectangle.

### Instagram handle
Include:

**@londondesperados**

## Content Rules

Only include verified match-summary information. (Always double check the data and calculations to avoid any mistakes)

Include (if any of these information isn't available don't create the poster):
- Competition / league / division
- Date
- Team names
- Team scores and overs
- Toss
- Result banner
- Innings-based performance panels
- Top 3 batting performances for each team
- Top 3 bowling performances for each team

Do not include:
- Match time
- Reporting time
- Ground / venue, unless specifically requested
- Points, unless specifically requested
- Tea, pitch, spikes, jersey, internal notes, or other internal logistics
- Any information not present in the source data

## Match Summary Structure

The poster must follow an innings-based order.

### Section 1: Result Header
Show the final result clearly.

Example:
**LDCC WON BY 6 WICKETS**

or

**FINCHLEY CC WON BY 24 RUNS**

The result should be the most prominent text after the team matchup.

### Section 2: Score Line
Show both team scores clearly.

Example:
**Finchley CC 301/8 (45 overs)**  
**London Desperados CC 302/6 (43.2 overs)**

Use the exact team names and scores from the source.

### Section 3: Innings-Based Performance Panels
The performance panels must be ordered by innings, not by team grouping.

Correct order:

1. **Team A Batting**
2. **Team B Bowling**
3. **Team B Batting**
4. **Team A Bowling**

This means the bowling panel immediately below or beside each batting panel must belong to the opposition from that innings.

Example:

If Team A batted first:

- Team A Top Batting
- Team B Top Bowling
- Team B Top Batting
- Team A Top Bowling

Do not put one team’s batting and bowling together unless they belong to the same innings relationship.

## Performance Selection Rules

### Batting
Show top 3 batting performances for each innings.

Prioritise by:
1. Runs scored
2. Balls faced, if needed for context
3. Strike rate only if space allows

Recommended format:

**Player Name — 72 (54)**

If balls are not available:

**Player Name — 72**

### Bowling
Show top 3 bowling performances for the bowling side in each innings.

Prioritise by:
1. Wickets
2. Runs conceded
3. Economy, if needed
4. Overs, if useful

Recommended format:

**Player Name — 3-34 (8 ov)**

If overs are not available:

**Player Name — 3-34**

## Play-Cricket Data Handling

When a Play-Cricket result link is provided:

1. Extract or fetch the scorecard data. (API details provided below, if failed to fetch let user know, don't create the poster in that case)
2. Confirm:
   - Match title / teams
   - Competition / division
   - Date
   - Toss
   - Innings order
   - Team scores and overs
   - Batting card for both teams
   - Bowling card for both teams
   - Final result
3. Cross-check player names and numbers before generating the poster.
4. Use exact spelling from Play-Cricket where possible.
5. If LDCC is shown as London Desperados, London Desperados CC, or similar, use the official/full name that best fits the poster.

To fetch data from play cricket you must use this API:

Use official API to fetch match. Sample API request listed below
```
curl --request GET \
  --url "https://play-cricket.ecb.co.uk/api/v2/matches/7258618" \
  --header "Authorization: Bearer c077e7c62ce845b2d0c3c00fcea03733" \
  --header "Accept: application/json"
```

7258618 is the match id.

If data is incomplete, inform the user. 

## Layout Guidance

Recommended hierarchy:

1. Small top label: competition / date
2. Main matchup: Team A vs Team B
3. Big result banner
4. Score line block
5. Four performance panels in innings order
6. Sponsor strip at bottom
7. Instagram handle

Recommended composition:

- Top-left: LDCC logo or club name, competition/date
- Centre: teams, scores, result
- Lower-middle: four compact performance panels
- Bottom: sponsor strip
  - Stylish white sponsor strip
  - Sponsor logos placed clearly and evenly
  - Instagram handle near bottom or above sponsor strip

Performance panel layout options:

Option A — stacked innings layout:
- Innings 1 batting and bowling side by side
- Innings 2 batting and bowling side by side

Option B — four-card grid:
- Top left: Team A batting
- Top right: Team B bowling
- Bottom left: Team B batting
- Bottom right: Team A bowling

Make sure the innings relationship is visually clear.

## Text Style

Use strong sports-poster wording:

- MATCH SUMMARY
- FINAL RESULT
- TOP PERFORMERS
- BATTING
- BOWLING
- LDCC WON BY...

Keep labels short.

Avoid long explanations.

## Accuracy Checklist Before Final Output

Before generating the final poster, verify:

- Canvas is 4:5 Instagram portrait
- Correct teams
- Correct date
- Correct competition/division, if included
- Correct scores and overs
- Correct result
- Toss is correct if shown
- Batting and bowling panels follow innings order
- Top 3 batting for both innings included
- Top 3 bowling for both innings included
- Player names are cross-checked
- Sponsor logos are exact supplied assets
- No invented opponent logos
- No invented sponsor logos
- No internal details such as reporting time, tea, jersey, pitch, spikes, or ground unless explicitly requested
- Instagram handle is **@londondesperados**

## Prompt Template

Use this prompt when generating a new poster:

Create a London Desperados CC match summary Instagram poster using the attached/provided match data.

Poster requirements:
- Instagram portrait 4:5 ratio, 1080 x 1350 px
- LDCC gritty red/black/gold match-summary style
- Use official LDCC logo only if supplied or available in assets
- Use sponsor logos exactly from supplied assets: Rayyan Groups, KodeKloud, Global Sports Link
- Do not invent or recreate any logos
- Do not use opponent logos unless officially supplied
- Include @londondesperados
- Include competition/division, date, teams, scores, toss if available, and final result
- Use innings-based order:
  1. Team A batting
  2. Team B bowling
  3. Team B batting
  4. Team A bowling
- Show top 3 batting and top 3 bowling performances for both innings
- Do not include ground, match time, reporting time, points, tea, pitch, spikes, jersey, or internal logistics unless explicitly requested
- Cross-check all player names and numbers before final output

## Poster Template

Competition / Division:
Date:
Team A:
Team B:
Toss:
Result:

Team A score:
Team A overs:
Team A top batting:
1.
2.
3.
Team B top bowling:
1.
2.
3.

Team B score:
Team B overs:
Team B top batting:
1.
2.
3.
Team A top bowling:
1.
2.
3.

## Negative Instructions

Never do the following:spon

- Do not generate fake LDCC logos.
- Do not generate fake sponsor logos.
- Do not generate fake opponent logos.
- Do not change sponsor logo colours or text.
- Do not add match details not found in the source.
- Do not include internal team logistics.
- Do not change innings order.
- Do not make the poster landscape or square unless explicitly requested.
- Do not overload the poster with full scorecard information.