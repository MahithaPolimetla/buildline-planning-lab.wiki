Overview
Buildline Planning Lab simulates a weekly inventory review for a fictional home-improvement retailer. It combines Python demand forecasting, a SQLite supplier scorecard, and a JavaScript replenishment engine. The dashboard lets planners compare scenarios, identify transfer opportunities, and estimate how much inventory to buy under a shared budget.
The demo includes 24 products across six departments, three distribution centers, 3,744 weekly demand observations, and 576 completed purchase order lines. All data is synthetic.
Run the dashboard
Open `docs/index.html` in a browser. The dashboard runs offline using committed data extracts. To regenerate the inputs and supplier scorecard, run `python3 build.py` from the repository root. The build uses Python's standard library.
Data flow
Stage	Source	Output
Generate inputs and backtest forecasts	`build.py`	Weekly demand, completed PO lines, and SKU-location planning inputs
Aggregate supplier performance	`scorecard.sql`	Supplier OTIF, average lead time, and lead-time variability
Allocate replenishment	`docs/planning.js`	Transfers, purchase quantities, unresolved units, and pack overage
Review and export	`docs/index.html` and `docs/ui.js`	Filtered scenario comparison and downloadable plan CSV
Forecasting and inventory policy
Python compares a four-week moving average with a 13-week seasonal naïve forecast at five rolling origins. Each origin evaluates the following four weeks. The method with lower weighted absolute percentage error (WAPE) is selected per SKU-location, and its next four weekly predictions are averaged for the planning rate.
WAPE = total absolute forecast error ÷ total actual demand.
Signed bias = total forecast minus actual demand, divided by total actual demand. Positive values indicate overforecasting.
Safety stock = service-target z-score × scenario weekly demand standard deviation × square root of scenario lead time in weeks, rounded up.
Reorder point = expected demand during lead time + safety stock, rounded up.
Inventory position = on-hand inventory + confirmed inbound − commitments.
Replenishment gap = the positive difference between the reorder point and inventory position.
Constrained replenishment
Rank SKU-location gaps by their value at unit cost.
Allocate same-SKU transfers from centers with available physical surplus. Each donor reserves its commitments and reorder point, and each allocation reduces the shared network transfer allowance.
Purchase against the remaining gap in whole packs, subject to the remaining network purchase budget.
Report unresolved units and pack overage separately. The CSV also includes the forecast model, WAPE, signed bias, and transfer sources.
Product and center filters change the view and export. Allocation runs across the full network.
Walkthrough · Supplier disruption
Select Supplier disruption in Scenario settings. The preset increases demand by 10%, adds 10 days to lead time, reduces the purchase budget to $300,000 and transfer capacity to 1,200 units, and switches to 24-unit purchase packs. The cycle-service target stays at 95%.
Network metric	Baseline	Supplier disruption
SKU-locations below reorder point	24	44
Transfer units	1,417	1,200
Purchase units	2,184	3,696
Estimated purchase spend	$161,376	$299,976
Unresolved units	0	5,563
The disruption consumes all transfer capacity and leaves $24 in the purchase budget. Export the plan to see which SKU-locations retain unresolved gaps after transfers and purchases.
Supplier scorecard and model scope
OTIF is the percentage of completed PO lines received by the promised day and in the full ordered quantity or more. The scorecard also reports average actual lead time and its population standard deviation.
The scenarios hold confirmed inbound quantities fixed. The allocation heuristic prioritizes gap value and does not model transfer transit time, freight cost, or supplier production capacity. Forecast accuracy is reported on the same rolling windows used for model selection.