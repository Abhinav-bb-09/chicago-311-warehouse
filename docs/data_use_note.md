# Data use note: City of Chicago 311 Service Requests

Read on: 2026-12-06
Source: City of Chicago Data Portal, dataset "311 Service Requests" (v6vf-nfxy), https://data.cityofchicago.org/d/v6vf-nfxy
Terms read: City of Chicago Data Portal "Data Terms of Use", text read on 2026-12-06.
This is my reading of the terms, not legal advice.

## Answers
1. Publishing analysis and a dashboard: allowed for "secondary or derivative" applications if the City's disclaimer is shown. The City can require a user to stop using its data at any time, for any reason.
2. Required disclaimer: yes. It is shown where the application can be accessed or downloaded. The text is below.
3. Attribution: no wording beyond the disclaimer. The dataset metadata names the City of Chicago, so we also write "Source: City of Chicago Data Portal".
4. Limits on automated access: not stated in the Terms. The data platform throttles requests, so we use an app token and pull politely.
5. Commercial use: not stated. No rights are granted beyond using the data. We do not use the City's logo or suggest the City endorses this work.

## Dataset metadata (checked 2026-12-06)
License field: "See Terms of Use". Attribution: City of Chicago. The description lists no extra terms.

## Disclaimer (copy word for word into the README, every dashboard page and every post)
> This site provides applications using data that has been modified for use from its original source, www.cityofchicago.org, the official website of the City of Chicago. The City of Chicago makes no claims as to the content, accuracy, timeliness, or completeness of any of the data provided at this site. The data provided at this site is subject to change at any time. It is understood that the data provided at this site is being used at one's own risk.

## Our rules
- Every page and post also says "Source: City of Chicago Data Portal" and that this is an independent analysis the City has not endorsed.
- Raw data is never committed to GitHub (data/ is in .gitignore).
- If the City asks us to stop, we take the dashboard and the repo down.
