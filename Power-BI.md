# Power BI, Excel and Fabric

Effort Tracker has an **OData feed** of the organization's effort records. Power BI, Excel and Microsoft Fabric open it
with their built-in *OData feed* connector and can refresh it on a schedule.

![Organization Settings › Power BI](images/power-bi.webp)

## The feed's address

**Organization Settings › Effort Tracker › Power BI** shows it, with a **Copy** button:

```
https://efforttrackerapi.sinaware.com/api/odata/v1/{organization}
```

For one project, add `/projects/` and the project's name.

## Signing in

Choose **Basic**: any user name, and as the password an Azure DevOps **personal access token** with *Work Items (Read)*
and *Identity (Read)*.

## In Power BI Desktop

1. **Get data › OData feed**, and paste the address.
2. Choose **Basic**: any user name, the token as the password.
3. Tick **EffortRecords**.
4. For incremental refresh, filter **Date** between *RangeStart* and *RangeEnd*: only those days are fetched.

The Power BI service refreshes it on a schedule with the same sign-in. In Excel, use **Data › Get Data › From Other
Sources › From OData Feed**; in Microsoft Fabric, the OData connector of a Dataflow.

## Who sees what

Organization administrators see the whole organization through the feed; everyone else sees their own records. Through a
project's address, everyone sees what Reports shows them in that project.

## Limits

The feed counts against the public API's limits for each token: 30 requests a minute and 250 an hour. Each request brings
about 5,000 records, with a link to the next page. A refresh reads each record once: each page goes on where
the last one stopped, however many records the organization holds. With `$orderby`, `$skip`, `$top` or `$count`, at
most 100,000 records may match: more is refused, with a message to refresh without them.

For your own tools, the [Public API](Public-API) reads the same data with a personal access token.
