## DALA-6369: Introduce Automated Request Creation Through Portfolios (API-impact)

Active monitoring of portfolios now automatically creates data requests for all monitored companies.

The previously separate Bulk Data Request feature has been removed. Its functionality is now handled through the Active Monitoring feature of portfolios.

When a company is added to a monitored portfolio, a data request is automatically created on behalf of the user. Likewise, enabling Active Monitoring for an existing portfolio will automatically generate requests for all companies contained in that portfolio.

To prevent unnecessary sourcing, automatic requests are only created when the company’s latest publication date lies between one month in the past and three months in the future.

## DALA-6409: Apply batch-based request reprioritization to new requests

Dataland has a nightly scheduled job in the so-called Batch Manager during which the priorities of existing requests are adjusted: from Low to High for users who became Premium Users during the last day, and from High to Low for users who lost their Premium User status. Before this ticket, these transformations were applied to requests of the old kind (stored in the Community Manager) with request status Open.

In this ticket, the Batch Manager was rewired to instead operate on requests of the new kind (stored in the Data Sourcing Service) with request status Open or Processing.