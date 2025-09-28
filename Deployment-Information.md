## How to deploy client

### SSG

We make use of [static site generation (SSG)](https://nextjs.org/docs/pages/building-your-application/deploying/static-exports) to avoid running a node.js server for the frontend. This means that we will have stale data unless we rebuild. This also means that [unsupported features](https://nextjs.org/docs/pages/building-your-application/deploying/static-exports#unsupported-features) must not be used.

### Production

Deployment to production is done through workflows:
1. Create a [_pull request_](https://github.com/UoaWDCC/uasc-web/compare/stable...master) from `master` to `stable` and merge 
>[!IMPORTANT]
> Make sure you use a **rebase merge**!!!!!
2. Cron scheduled deployment of the `stable` branch every 30 minutes or dispatch of [`deploy-client-production.yml`](https://github.com/UoaWDCC/uasc-web/actions/workflows/deploy-client-production.yml)`

### Staging

- On pull request it is deployed via [`firebase-client-hosting-pull-request.yml`](https://github.com/UoaWDCC/uasc-web/actions/workflows/firebase-client-hosting-pull-request.yml) to a preview channel (**NOT** one of the domains listed below)
- On merge it is automatically deployed to the staging site via [`firebase-client-hosting-merge.yml`](https://github.com/UoaWDCC/uasc-web/actions/workflows/firebase-client-hosting-merge.yml)

## How to deploy back-end

### Production

You will have to dispatch [`CD-Pipeline.yml`](https://github.com/UoaWDCC/uasc-web/actions/workflows/cd-pipeline.yml) manually with the correct environment set. 

### Staging

Will automatically be deployed on merge to master through [`CD-Pipeline.yml`](https://github.com/UoaWDCC/uasc-web/actions/workflows/cd-pipeline.yml)

## Staging

**Frontend**: https://staging.uasc.co.nz

**Backend**: https://server-staging.uasc.co.nz

## Production

**Frontend**: https://uasc.co.nz (Hosted on Cloudflare pages)
- Contact WDCC for information about DNS config for the domain

**Backend**: https://server.uasc.co.nz

>[!NOTE]
>The status of the **production** API and Website can be monitored at https://stats.uptimerobot.com/df4pbd5X0c

## Firebase

We have **two** separate firebase projects for Staging and Prod. The service account for the prod instance will **not** be shared. Contact any of the contributors for access to the *staging* service account or client sdk.

## Sanity.io

There are *two* separate projects for sanity, which require different env variables
- Project shared by local and preview 
- Project shared by staging and production

## Secrets

We have a variety of secrets used for deployment. 

## Google sheet members action

To setup the google sheet members action, we the following secrets:

* `MEMBERS_GOOGLE_SHEET_ID`, `MEMBERS_GOOGLE_SPREADSHEET_ID` - These are obtained from the following:
```
https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit?gid=SHEET_ID#gid=SHEET_ID
                                          ^^^^^^^                ^[1]
```
>[!NOTE] 
> [1] Note that `GOOGLE_SHEET_ID` isn't the number `sheet_id` found in the URL  but the one on the bottom left of the google sheet. E.g. `Sheet1`. 
> 
> <img width="233" alt="Screenshot 2024-10-05 at 4 06 30 PM" src="https://github.com/user-attachments/assets/45ed18af-b5e4-4e3e-af5d-2aae119135f8">

>[!IMPORTANT]
> We need to create a google sheet if one doesn't exist yet and **share** this sheet with the `GOOGLE_SERVICE_ACCOUNT_JSON.client_email`!


* `GOOGLE_SERVICE_ACCOUNT_JSON` - This is just the json generated in google apis
> [!NOTE]
> We need to enable the [Google Sheets API](https://console.developers.google.com/apis/api/sheets.googleapis.com/overview)
>
> <img width="300" alt="Screenshot 2024-10-05 at 3 43 06 PM" src="https://github.com/user-attachments/assets/85b48b49-9217-4360-9c2a-c498a1c55def">
* The other environment variables are self explanatory and required as below:
  * `BASE_URL` - backend url used to fetch all the users
  * `NEXT_PUBLIC_FIREBASE_API_KEY` - the public client api key