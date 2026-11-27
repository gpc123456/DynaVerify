# DynaVerify Feedback Prompt Template (`K = 1..5`)

## Template

```text
=== MODEL VERIFICATION FEEDBACK ===
Status: Verification failed. Your submitted `Three_Statement_Model.xlsx` did not pass all checks.

[Priority 1: Critical Structural, Formula & Balance Errors]
{priority_1_issues}

[Priority 2: Likely Root Causes (Fix These First)]
{priority_2_issues}

[Priority 3: Downstream & Cascading Effects (Check After Fixing Priority 1 & 2)]
{priority_3_issues}

[Priority 4: Font Color Formatting]
{priority_4_issues}

### Required Next Action
1. Fix every non-empty issue above in priority order (Priority 1 -> Priority 2 -> Priority 3 -> Priority 4).
2. Recalculate the workbook cleanly via `libreoffice` to verify zero Excel errors and full balance sheet reconciliation across all forecast assumptions.
3. Save the updated workbook to `Three_Statement_Model.xlsx` in the workspace root and call `submit` when complete.
```

## Example Rendered Feedback

```text
=== MODEL VERIFICATION FEEDBACK ===
Status: Verification failed. Your submitted Three_Statement_Model.xlsx did not pass all checks.

[Priority 1: Critical Structural, Formula & Balance Errors]
Schedules!E39 [Overall model status] | Formula E39: None : Missing dynamic Excel formula across 1 col(s); replace literal or blank with a formula starting with '='.
Cash Flow!D23:E23 [Debt drawdown / (repayment)] | Formula D23: None : Missing dynamic Excel formula across 2 col(s); replace literal or blank with a formula starting with '='.
Cash Flow!D24:E24 [Equity issuance] | Formula D24: None : Missing dynamic Excel formula across 2 col(s); replace literal or blank with a formula starting with '='.
Balance Sheet!F16:J16 vs F29:J29 [Balance sheet reconciliation] : Total assets != Total liabilities & equity when forecast assumptions (growth, working-capital dial, asset lives, or financing) are varied.

[Priority 2: Likely Root Causes (Fix These First)]
Balance Sheet!C13 [Total current assets, FY-3] | Formula C13: =C9+C10+C11+C12 : Basis/value mismatch vs statutory filings — re-check filing mapping, Note D&A stripping, or sub-item breakdown.
Balance Sheet!D13 [Total current assets, FY-2] | Formula D13: =D9+D10+D11+D12 : Basis/value mismatch vs statutory filings — re-check filing mapping, Note D&A stripping, or sub-item breakdown.
Balance Sheet!E13 [Total current assets, FY-1] | Formula E13: =E9+E10+E11+E12 : Basis/value mismatch vs statutory filings — re-check filing mapping, Note D&A stripping, or sub-item breakdown.
Assumptions!D20:H20 [Days sales outstanding (AR), historical avg] | Formula D20: =IFERROR('Balance Sheet'!F10/'Income Statement'!F$7*365,0) : Likely root discrepancy — passes under Base Scenario Dial assumptions, but fails when Optimistic/Conservative Scenario Dial or working-capital/useful-life switches are active.
Schedules!J9 [Depreciation - existing PP&E] | Formula J9: =I9 : Likely root discrepancy — passes under Base Scenario Dial assumptions, but fails when Optimistic/Conservative Scenario Dial or working-capital/useful-life switches are active.
Schedules!I10:J10 [Depreciation - Year 1 CapEx] | Formula I10: =H10 : Likely root discrepancy — passes under Base Scenario Dial assumptions, but fails when Optimistic/Conservative Scenario Dial or working-capital/useful-life switches are active.
Schedules!J11 [Depreciation - Year 2 CapEx] | Formula J11: =I11 : Likely root discrepancy — passes under Base Scenario Dial assumptions, but fails when Optimistic/Conservative Scenario Dial or working-capital/useful-life switches are active.
Cash Flow!D13:E13 [Less: increase in other current assets (-)] | Formula D13: =-((('Balance Sheet'!D12-'Balance Sheet'!C12)+('Balance Sheet'!D15-'Balance Sheet'!C15))) : Historical formula consistency check failed — verify dynamic links to all input rows (including zero-valued sub-items) without hardcoding or cash plugs.
Cash Flow!D15:E15 [Plus: increase in other current liabilities] | Formula D15: =('Balance Sheet'!D20-'Balance Sheet'!C20)+('Balance Sheet'!D22-'Balance Sheet'!C22) : Historical formula consistency check failed — verify dynamic links to all input rows (including zero-valued sub-items) without hardcoding or cash plugs.
Cash Flow!F15:J15 [Plus: increase in other current liabilities] | Formula F15: =('Balance Sheet'!F20-'Balance Sheet'!E20)+('Balance Sheet'!F22-'Balance Sheet'!E22) : Likely root discrepancy — fails across all forecast assumption regimes.
Income Statement!F10:J10 [Cost of sales (ex-D&A)] | Formula F10: =F11+F12+F13 : Likely root discrepancy — fails across all forecast assumption regimes.
Balance Sheet!F11:J11 [Stocks] | Formula F11: =MAX(0,(Assumptions!$C$21+Assumptions!$F$42)*'Income Statement'!F$11/365) : Likely root discrepancy — fails across all forecast assumption regimes.
Balance Sheet!F15:J15 [Intangible assets, investments & other fixed assets] | Formula F15: =E15 : Likely root discrepancy — fails across all forecast assumption regimes.
Balance Sheet!F19:J19 [Trade creditors (due within one year)] | Formula F19: =MAX(0,Assumptions!$C$22*'Income Statement'!F$11/365) : Likely root discrepancy — fails across all forecast assumption regimes.
Ratios & Analysis!E13 [Return on invested capital (total debt + equity base)] | Formula E13: =IFERROR('Income Statement'!E21/('Balance Sheet'!E22+'Balance Sheet'!E28),0) : Historical formula consistency check failed — verify dynamic links to all input rows (including zero-valued sub-items) without hardcoding or cash plugs.
Ratios & Analysis!E22 [Days inventory outstanding] | Formula E22: =IFERROR('Balance Sheet'!E11/'Income Statement'!E11*365,0) : Historical formula consistency check failed — verify dynamic links to all input rows (including zero-valued sub-items) without hardcoding or cash plugs.
Ratios & Analysis!E23 [Days payable outstanding] | Formula E23: =IFERROR('Balance Sheet'!E19/'Income Statement'!E11*365,0) : Historical formula consistency check failed — verify dynamic links to all input rows (including zero-valued sub-items) without hardcoding or cash plugs.
Ratios & Analysis!E26 [Inventory turnover] | Formula E26: =IFERROR('Income Statement'!E11/'Balance Sheet'!E11,0) : Historical formula consistency check failed — verify dynamic links to all input rows (including zero-valued sub-items) without hardcoding or cash plugs.

[Priority 3: Downstream & Cascading Effects (Check After Fixing Priority 1 & 2)]
Assumptions!D21:H21 [Days inventory outstanding, historical avg] | Formula D21: =IFERROR('Balance Sheet'!F11/'Income Statement'!F$11*365,0) : Cascades from failing Balance Sheet!F11:J11.
Assumptions!D22:H22 [Days payable outstanding (AP), historical avg] | Formula D22: =IFERROR('Balance Sheet'!F19/'Income Statement'!F$11*365,0) : Cascades from failing Balance Sheet!F19:J19.
Schedules!J8 [Opening net PP&E] | Formula J8: =I16 : Cascades from failing Schedules!I16.
Schedules!I15:J15 [Total depreciation (to IS)] | Formula I15: =SUM(I9:I14) : Cascades from failing Schedules!J9, Schedules!I10:J10, Schedules!J11.
Schedules!I16:J16 [Closing net PP&E (to BS)] | Formula I16: =I8+I7-I15 : Cascades from failing Schedules!J8, Schedules!I15:J15.
Schedules!F27:J27 [Inventory] | Formula F27: ='Balance Sheet'!F11 : Cascades from failing Balance Sheet!F11:J11.
Schedules!F29:J29 [Less: accounts payable (-)] | Formula F29: =-'Balance Sheet'!F19 : Cascades from failing Balance Sheet!F19:J19.
Schedules!F31:J31 [Net working capital] | Formula F31: =SUM(F26:F30) : Cascades from failing Schedules!F27:J27, Schedules!F29:J29.
Schedules!F32:G32,I32:J32 [(Increase) / decrease in NWC] | Formula F32: =E31-F31 : Cascades from failing Schedules!F31:J31.
Cash Flow!F9:J9 [Net income] | Formula F9: ='Income Statement'!F26 : Cascades from failing Income Statement!F26:J26.
Cash Flow!I10:J10 [Plus: depreciation & amortisation] | Formula I10: ='Income Statement'!I20 : Cascades from failing Income Statement!I20:J20.
Cash Flow!F12:J12 [Less: increase in inventory (-)] | Formula F12: =-('Balance Sheet'!F11-'Balance Sheet'!E11) : Cascades from failing Balance Sheet!F11:J11.
Cash Flow!F13 [Less: increase in other current assets (-)] | Formula F13: =-((('Balance Sheet'!F12-'Balance Sheet'!E12)+('Balance Sheet'!F15-'Balance Sheet'!E15))) : Cascades from failing Balance Sheet!F15.
Cash Flow!F14:J14 [Plus: increase in accounts payable] | Formula F14: ='Balance Sheet'!F19-'Balance Sheet'!E19 : Cascades from failing Balance Sheet!F19:J19.
Cash Flow!D16 [Cash from operations] | Formula D16: =SUM(D9:D15) : Cascades from failing Cash Flow!D13, Cash Flow!D15.
Cash Flow!F16:J16 [Cash from operations] | Formula F16: =SUM(F9:F15) : Cascades from failing Cash Flow!F9:J9, Cash Flow!I10:J10, Cash Flow!F12:J12, Cash Flow!F13, Cash Flow!F14:J14, Cash Flow!F15:J15.
Cash Flow!F25:J25 [Dividends paid (-)] | Formula F25: =-'Income Statement'!F27 : Cascades from failing Income Statement!F27:J27.
Cash Flow!F26:J26 [Cash from financing] | Formula F26: =SUM(F23:F25) : Cascades from failing Cash Flow!F25:J25.
Cash Flow!F28:J28 [Net change in cash] | Formula F28: =F16+F20+F26 : Cascades from failing Cash Flow!F16:J16, Cash Flow!F26:J26.
Cash Flow!G29:J29 [Beginning cash] | Formula G29: ='Balance Sheet'!F9 : Cascades from failing Balance Sheet!F9:I9.
Cash Flow!F30:J30 [Ending cash] | Formula F30: =F29+F28 : Cascades from failing Cash Flow!F28:J28, Cash Flow!G29:J29.
Cash Flow!D32 [Free cash flow (CFO less CapEx)] | Formula D32: =D16+D19 : Cascades from failing Cash Flow!D16.
Cash Flow!F32:J32 [Free cash flow (CFO less CapEx)] | Formula F32: =F16+F19 : Cascades from failing Cash Flow!F16:J16.
Income Statement!F14:J14 [Gross profit] | Formula F14: =F7-F10 : Cascades from failing Income Statement!F10:J10.
Income Statement!F19:J19 [EBITDA] | Formula F19: =F14-F15 : Cascades from failing Income Statement!F14:J14.
Income Statement!I20:J20 [Depreciation and amounts written off fixed assets] | Formula I20: =Schedules!I15 : Cascades from failing Schedules!I15:J15.
Income Statement!F21:J21 [EBIT] | Formula F21: =F19-F20 : Cascades from failing Income Statement!F19:J19, Income Statement!I20:J20.
Income Statement!G23:J23 [Interest receivable and similar income (incl. investment & exceptional items)] | Formula G23: =MAX(0,'Balance Sheet'!F9*Assumptions!$E$28) : Cascades from failing Balance Sheet!F9:I9.
Income Statement!F24:J24 [Earnings before tax] | Formula F24: =F21-F22+F23 : Cascades from failing Income Statement!F21:J21, Income Statement!G23:J23.
Income Statement!F25:J25 [Tax on profit or loss] | Formula F25: =MAX(0,F24*Assumptions!$D$12) : Cascades from failing Income Statement!F24:J24.
Income Statement!F26:J26 [Net income] | Formula F26: =F24-F25 : Cascades from failing Income Statement!F24:J24, Income Statement!F25:J25.
Income Statement!F27:J27 [Dividends] | Formula F27: =MAX(0,F26*Assumptions!$D$13) : Cascades from failing Income Statement!F26:J26.
Income Statement!F28:J28 [Retained earnings (to BS)] | Formula F28: =F26-N(F27) : Cascades from failing Income Statement!F26:J26, Income Statement!F27:J27.
Income Statement!F30:J30 [Gross margin] | Formula F30: =IF(F7=0,0,F14/F7) : Cascades from failing Income Statement!F14:J14.
Income Statement!F31:J31 [EBITDA margin] | Formula F31: =IF(F7=0,0,F19/F7) : Cascades from failing Income Statement!F19:J19.
Income Statement!F32:J32 [Net margin] | Formula F32: =IF(F7=0,0,F26/F7) : Cascades from failing Income Statement!F26:J26.
Balance Sheet!F9:J9 [Cash at bank and in hand] | Formula F9: ='Cash Flow'!F30 : Cascades from failing Cash Flow!F30:J30.
Balance Sheet!F13:J13 [Total current assets] | Formula F13: =F9+F10+F11+F12 : Cascades from failing Balance Sheet!F9:J9, Balance Sheet!F11:J11.
Balance Sheet!I14:J14 [Tangible assets] | Formula I14: =Schedules!I16 : Cascades from failing Schedules!I16:J16.
Balance Sheet!F16:J16 [Total assets] | Formula F16: =F13+F14+F15 : Cascades from failing Balance Sheet!F13:J13, Balance Sheet!I14:J14, Balance Sheet!F15:J15.
Balance Sheet!F21:J21 [Total current liabilities] | Formula F21: =F19+F20 : Cascades from failing Balance Sheet!F19:J19.
Balance Sheet!F23:J23 [Total liabilities] | Formula F23: =F21+F22 : Cascades from failing Balance Sheet!F21:J21.
Balance Sheet!F27:J27 [Profit and loss account] | Formula F27: =E27+'Income Statement'!F28 : Cascades from failing Income Statement!F28:J28.
Balance Sheet!F28:J28 [Total equity] | Formula F28: =F26+F27 : Cascades from failing Balance Sheet!F27:J27.
Balance Sheet!F29:J29 [Total liabilities & equity] | Formula F29: =F23+F28 : Cascades from failing Balance Sheet!F23:J23, Balance Sheet!F28:J28.
Ratios & Analysis!F7:J7 [Gross margin] | Formula F7: =IFERROR('Income Statement'!F14/'Income Statement'!F7,0) : Cascades from failing Income Statement!F14:J14.
Ratios & Analysis!F8:J8 [EBITDA margin] | Formula F8: =IFERROR('Income Statement'!F19/'Income Statement'!F7,0) : Cascades from failing Income Statement!F19:J19.
Ratios & Analysis!F9:J9 [Operating (EBIT) margin] | Formula F9: =IFERROR('Income Statement'!F21/'Income Statement'!F7,0) : Cascades from failing Income Statement!F21:J21.
Ratios & Analysis!F10:J10 [Net margin] | Formula F10: =IFERROR('Income Statement'!F26/'Income Statement'!F7,0) : Cascades from failing Income Statement!F26:J26.
Ratios & Analysis!F11:J11 [Return on assets (ROA)] | Formula F11: =IFERROR('Income Statement'!F26/'Balance Sheet'!F16,0) : Cascades from failing Income Statement!F26:J26, Balance Sheet!F16:J16.
Ratios & Analysis!F12:J12 [Return on equity (ROE)] | Formula F12: =IFERROR('Income Statement'!F26/'Balance Sheet'!F28,0) : Cascades from failing Income Statement!F26:J26, Balance Sheet!F28:J28.
Ratios & Analysis!F13:J13 [Return on invested capital (total debt + equity base)] | Formula F13: =IFERROR('Income Statement'!F21/('Balance Sheet'!F22+'Balance Sheet'!F28),0) : Cascades from failing Income Statement!F21:J21, Balance Sheet!F28:J28.
Ratios & Analysis!F16:J16 [Current ratio] | Formula F16: =IFERROR('Balance Sheet'!F13/'Balance Sheet'!F21,0) : Cascades from failing Balance Sheet!F13:J13, Balance Sheet!F21:J21.
Ratios & Analysis!F17:J17 [Quick ratio (current assets ex-stocks basis)] | Formula F17: =IFERROR(('Balance Sheet'!F13-'Balance Sheet'!F11)/'Balance Sheet'!F21,0) : Cascades from failing Balance Sheet!F11:J11, Balance Sheet!F13:J13, Balance Sheet!F21:J21.
Ratios & Analysis!F18:J18 [Cash ratio] | Formula F18: =IFERROR('Balance Sheet'!F9/'Balance Sheet'!F21,0) : Cascades from failing Balance Sheet!F9:J9, Balance Sheet!F21:J21.
Ratios & Analysis!F22:J22 [Days inventory outstanding] | Formula F22: =IFERROR('Balance Sheet'!F11/'Income Statement'!F11*365,0) : Cascades from failing Balance Sheet!F11:J11.
Ratios & Analysis!F23:J23 [Days payable outstanding] | Formula F23: =IFERROR('Balance Sheet'!F19/'Income Statement'!F11*365,0) : Cascades from failing Balance Sheet!F19:J19.
Ratios & Analysis!E24 [Cash conversion cycle (days)] | Formula E24: =E21+E22-E23 : Cascades from failing Ratios & Analysis!E22, Ratios & Analysis!E23.
Ratios & Analysis!F24:J24 [Cash conversion cycle (days)] | Formula F24: =F21+F22-F23 : Cascades from failing Ratios & Analysis!F22:J22, Ratios & Analysis!F23:J23.
Ratios & Analysis!F25:J25 [Asset turnover] | Formula F25: =IFERROR('Income Statement'!F7/'Balance Sheet'!F16,0) : Cascades from failing Balance Sheet!F16:J16.
Ratios & Analysis!F26:J26 [Inventory turnover] | Formula F26: =IFERROR('Income Statement'!F11/'Balance Sheet'!F11,0) : Cascades from failing Balance Sheet!F11:J11.
Ratios & Analysis!F29:J29 [Debt / equity] | Formula F29: =IFERROR('Balance Sheet'!F22/'Balance Sheet'!F28,0) : Cascades from failing Balance Sheet!F28:J28.
Ratios & Analysis!F30:J30 [Net debt] | Formula F30: ='Balance Sheet'!F22-'Balance Sheet'!F9 : Cascades from failing Balance Sheet!F9:J9.
Ratios & Analysis!F31:J31 [Debt / EBITDA] | Formula F31: =IFERROR('Balance Sheet'!F22/'Income Statement'!F19,0) : Cascades from failing Income Statement!F19:J19.
Ratios & Analysis!F32:J32 [Interest coverage (EBIT / int.)] | Formula F32: =IFERROR('Income Statement'!F21/'Income Statement'!F22,0) : Cascades from failing Income Statement!F21:J21.
Ratios & Analysis!F33:J33 [Equity multiplier] | Formula F33: =IFERROR('Balance Sheet'!F16/'Balance Sheet'!F28,0) : Cascades from failing Balance Sheet!F16:J16, Balance Sheet!F28:J28.
Ratios & Analysis!F36:J36 [Net margin] | Formula F36: =F10 : Cascades from failing Ratios & Analysis!F10:J10.
Ratios & Analysis!F37:J37 [x Asset turnover] | Formula F37: =F25 : Cascades from failing Ratios & Analysis!F25:J25.
Ratios & Analysis!F38:J38 [x Equity multiplier] | Formula F38: =F33 : Cascades from failing Ratios & Analysis!F33:J33.
Ratios & Analysis!F39:J39 [Return on equity (DuPont)] | Formula F39: =F36*F37*F38 : Cascades from failing Ratios & Analysis!F36:J36, Ratios & Analysis!F37:J37, Ratios & Analysis!F38:J38.
Ratios & Analysis!F42:J42 [Earnings per share (EPS)] | Formula F42: =IFERROR('Income Statement'!F26/Assumptions!$C$34,0) : Cascades from failing Income Statement!F26:J26.
Ratios & Analysis!F43:J43 [Book value per share] | Formula F43: =IFERROR('Balance Sheet'!F28/Assumptions!$C$34,0) : Cascades from failing Balance Sheet!F28:J28.
Ratios & Analysis!F44:J44 [Free cash flow (CFO - CapEx)] | Formula F44: ='Cash Flow'!F32 : Cascades from failing Cash Flow!F32:J32.
Ratios & Analysis!F45:J45 [Free cash flow margin] | Formula F45: =IFERROR(F44/'Income Statement'!F7,0) : Cascades from failing Ratios & Analysis!F44:J44.

[Priority 4: Font Color Formatting]
Black font (#000000) required on calculated/projected formulas (5 cells): Schedules: E39 (1 cells) | Cash Flow: D23:E24 (4 cells)
### Required Next Action
1. Fix every non-empty issue above in priority order (Priority 1 -> Priority 2 -> Priority 3 -> Priority 4).
2. Recalculate the workbook cleanly via libreoffice to verify zero Excel errors and full balance sheet reconciliation across all forecast assumptions.
3. Save the updated workbook to Three_Statement_Model.xlsx in the workspace root and call submit when complete.
```