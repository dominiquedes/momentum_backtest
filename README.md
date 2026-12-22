# ReadME

A momentum backtest on 3M daily prices for 503 stocks in Python and SQL, and measured how survivorship bias inflated returns.

Data: load both files into SQL and check for bad prices and zero-volume days.
Signal: each month, rank stocks by their past 12-month return, skipping the latest month.
Backtest: buy the top 10%, using only stocks already in the index, and subtract trading costs.
Evaluation: report Sharpe ratio, worst drop and results by sector. Choose settings on 2000–2015, then test once on 2016–2026.
Write-up: a short report and a simple dashboard.