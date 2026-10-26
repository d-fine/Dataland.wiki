# Breaking API changes 
## DALA-7809 Modify proxy data model 
A company (the parent) can now proxy the data of another company (the child) across all frameworks for a defined range of reporting periods. The previous model, which was limited to a single framework and reporting period per entry, could not express this. 
This is a api-breaking change for the backend-api/company-proxy-controller, since fields haved been edited, removed or added. 

## DALA-7870: Adapt portfolio page to display proxy relations
Portfolios now show which companies are covered by a proxy. If a company in your portfolio is used as a proxy for one or more other companies, a new column "Proxy for" appears on the portfolio page. It lists the companies being proxied, see screenshot 1. You can click on a company name to open that company's page, as long as that company is also in your portfolio.

If your portfolio has no proxy relationships, the portfolio page looks the same as before.

Portfolio downloads (.csv, .xlsx and .json) now always include the "Proxy for" column, see screenshot 2 for an .xlsx example. If a company proxies several companies, their names are separated by a pipe, e.g. "Company A | Company B". If the portfolio has no proxy relationships, the column is empty.

<img width=100% alt="Screenshot1" src="https://github.com/user-attachments/assets/1af3cbe1-fb64-454f-b9c8-84aef3e3dd3f" />

<img width=100% alt="Screenshot2" src="https://github.com/user-attachments/assets/05ca9846-600f-4233-86d9-3ad1fe34efb2" />