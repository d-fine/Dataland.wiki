# DALA-8019 Accept Dataland Quality Assurance AI Bot data points without quality
Dataland's quality assurance team can now accept data points suggested by our Quality Assurance AI Bot even when they come without a quality rating. This helps us correct and complete datasets more efficiently.

# DALA-7974 Connect proxy finder to ai
When a subsidiary lacks its own reporting data, Dataland uses a parent company as a "proxy" to stand in for it (e.g., Volkswagen AG representing Audi AG). Previously, these relationships were mapped manually.
With DALA-7974, the proxy provider now uses OpenAI to automatically suggest suitable parent companies, complete with a confidence score and reasoning. Currently visible to admins only, this update lays the groundwork for broader data coverage across non-reporting companies.

# DALA-7582 Convert SFDR and PCAF KPI to calculated fields
We added new calculation rules to the PCAF and SFDR frameworks. That means KPIs that could be calculated from other previously existing KPIs in the frameworks now automatically are.

# DALA-8057 Fix PCAF "Company exchange status" edit modal
As part of this story we added the option to edit the fields "Company exchange status" as well as "Main PCAF sector" manually after the review. This will help us correct errors in data entries more efficiently.

# DALA-7980 Clean Up the Assurance Data Point
The assurance provider is now displayed as part of the assurance data point, rather than in a separate row. Reviewers can also add a comment to provide context about the assurance or its provider. In full portfolio downloads, the comment is included only when one has been added, values-only downloads remain unchanged.