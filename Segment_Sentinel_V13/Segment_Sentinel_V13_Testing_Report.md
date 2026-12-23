# Test case workbook update

The latest test case workbook records the findings for both CJA and Adobe Analytics. The original report below describes the application checks and the Global segment rules.

## Latest verification

- Adobe returned 236 CJA segments and 1,881 Adobe Analytics segments. All 86 names in the QA segment list were present in their listed Data Views or report suites.
- The saved comparison checks covered 105 CJA cases and 23 Adobe Analytics cases. The results matched the earlier checks.
- The workbook records four open CJA issues. The fourth issue is that the approval status, dashboard count and dashboard name overlap in the Global segment panel at a screen width of 390 pixels.
- No Adobe Analytics failures were confirmed. The report suite used by the panels for “Ideal New Visitor Segment” and “Comparison operators” still needs to be checked in Workspace.
- The workbook retains five earlier local Adobe Analytics tests and one CJA test replayed using earlier saved data. These cases are labelled in the Status column.
- The browser checks covered report generation, scorecards, search, paging, links and downloads. Six Excel downloads were reopened in LibreOffice. The 10,491 Adobe Analytics comparison scores opened as numbers.
- The updated workbook has 143 CJA success cases, four CJA failures and two cases marked NA. It has 80 Adobe Analytics success cases and no confirmed Adobe Analytics failures.

The counts reflect the accessible Adobe account and the data available during testing. The linked Adobe destination pages require an authorised sign-in.

---

# Segment Sentinel V13 | Verification

## What changed in Adobe Analytics

Choose **Adobe Analytics → All Report Suites → 85% → Generate Dashboard**. Select **View segments** on the Global segments card. The team’s rule uses the report suite of the panel that actually uses the segment. We compare this with the suite where the segment was last saved. It does not tell us where the segment was first created.

A segment is Global when a panel uses it in a different suite from the saved suite, or when it is used in more than one suite. A single dashboard can be enough. Sharing or publishing a segment alone does not make it Global. Adobe’s built-in templates are excluded. The older test cases that expected those templates in Global have been superseded.

The Global panel lists report suites and dashboards as bullet points. Each dashboard counts once. Segment names open in a new tab and have no underline. The header explains how to open a definition. A single-suite report hides the Global card, charts and list. It compares the saved segments in that suite.

## Four confirmed Global segments

| Segment | Suite last saved | Report suites used in | Dashboards |
|---|---|---|---:|
| Exclude purchase thank you page | Demo Data 7616 | Demo Data 7616 and Analytics Training | 12 |
| Page name(contact us) | Analytics Training | book store | 1 |
| Edge_Browser | ssp.com | ssp.com and demo | 3 |
| Visits – in Last 30 Days | Luma eCommerce | AEPPractice1SD and Luma eCommerce | 2 |

**Single Order** stays in regular analysis. The project called KPI Dashboard shows Adobe Analytics Demo Testing at the project level. The panel using Single Order uses Demo Data 7616. This matches the suite on the segment. Conversely, Page name(contact us) would have been missed if we had checked only the project suite.

## Two segments to check in Workspace

Both segments were last saved against Geometrix Global. The projects show Demo Data 7616. Adobe returned blank suite IDs on the panels using the segments.

| Segment | Open these dashboards from Segments to check |
|---|---|
| Ideal New Visitor Segment | ACE Exam - Doubts, Workspace Training, Training - Aug 2019 |
| Comparison operators | Training - Aug 2019 |

Check the report suite selector on the panel that uses each segment. Until that is clear, the app keeps these two out of Global, Exact, Near, Unique and cleanup recommendations. If an older project shows the same suite as the saved segment and gives no indication of any other suite, the app treats it as same-suite usage. Results cover the Workspace projects accessible to the configured Adobe account.

## Live results at 85%

| Scope | Saved | Compared | Global | To check | Exact pairs | Near pairs | Unique segments |
|---|---:|---:|---:|---:|---:|---:|---:|
| AA · All Report Suites | 1,881 | 1,875 | 4 | 2 | 4,374 | 890 | 702 |
| AA · Demo Data 7616 | 1,757 | 1,757 | Hidden | 0 | 4,337 | 890 | 612 |
| CJA · All Data Views | 236 | 233 | 3 | 0 | 85 | 88 | 88 |
| CJA · CJA - MCP Analysis - SD | 191 | 191 | Hidden | 0 | 85 | 80 | 66 |

The Exact and Near cards count distinct segments. The table above counts pairs. One segment can appear in many pairs. In All Report Suites, 1,078 segments had an exact match, 412 had a near match and 317 had both. Adding the 702 unique segments gives 1,875 after deducting the overlap. The 29 published segments are a separate count across the saved inventory.

## What was tested

- The live checks covered 882 accessible AA projects and 14 CJA projects. I separately examined all 197 AA project definitions that reference saved segments. The four confirmed rows matched the Global card, both charts and the full Global download. Filtering by book store exported just Page name(contact us).
- I checked all 86 segment names in the previous QA inventory. The 105 CJA and 23 AA saved comparisons and group checks matched the earlier results. The approved repeat-visitor segment is now used in three projects. Its current usage cannot demonstrate the old zero-usage condition.
- Using the captured Adobe records, I checked all 29 suites and three Data Views that contained saved segments. I replayed the six thresholds from 70% to 95% on the combined reports, Demo Data 7616 and CJA - MCP Analysis - SD. I also checked Segmentation Analysis at 80% and 85%. These were 55 report runs. The pair check enumerated every possible pair within a suite or view using the application's rule normalisation and an independent score calculation. At 85% the combined reports had 1,541,650 eligible AA pairs and 18,524 eligible CJA pairs before filtering by similarity.
- The six earlier AA fixes were rechecked. Pairwise Comparison and its old shortcut stay hidden. UK Visits keeps 11 used segments and identifies 28 unused copies for owner review. Visitor from UK and India keeps six used segments and flags 19 for review. Unique and Global show readable names without IDs underneath. The Global check uses the new four saved segments.
- I checked the two tabs, search, keyboard controls, scrolling, pagination, reopening a closed loading tab, refresh, empty results, scorecards, segment links and dashboard links in Chrome. The logo loaded on 12 page and screen-size checks. I checked link targets and new-tab behaviour in the markup. The destination pages still require an authorised Adobe sign-in.
- I verified four inventory CSV files and opened six Excel downloads in LibreOffice. All 10,491 AA comparison scores and the numeric counts in the CJA and Global downloads stayed numeric. The CJA group sheets matched the dashboard. Its All Data Views CSV covers the 233 compared segments and omits the three Global segments. AA's full CSV covers all 1,881 saved segments.
- Separate local checks covered 324 cross-suite combinations, 7,503 AA and 3,307 CJA comparison cases, 79 targeted regression checks and 9,288 AA recommendation checks. Additional checks covered inaccessible projects, repeated segment references, mixed-suite panels, same names with different IDs, blank suites, no Global results and an all-Global inventory. No Adobe data or sharing settings were changed.

## CJA observations for the team

The supplied CJA file is unchanged. These are separate from the AA changes.

1. At 390 pixels, the Details heading is too narrow. Some Global columns overlap. Keyboard focus can leave the button after opening group details or changing the page.
2. When an Exact search returns no rows, clicking View groups again keeps the previous search. Select Clear Search to see all groups.
3. All Data Views printed 189 pairs in the terminal. The dashboard showed 173 pairs because it excluded 16 cross-view pairs. Use the dashboard and the group export for same-view results.
