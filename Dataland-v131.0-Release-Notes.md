# DALA-7700 Remove upload possibility for PCAF framework
We removed the possibility to upload PCAF framework data. All KPIs from the PCAF framework are instead taken from corresponding SFDR datasets. To ensure that, the KPI "Fiscal Year Deviation" that existed in PCAF, but not in SFDR was removed from PCAF. Download and view of PCAF data remains unchanged.

# DALA-8069 Java4Shell corruption vulnerability long-term fix
A memory-corruption vulnerability in OpenJDKs Base64 decoder was discovered recently. We updated all of Datalands services using OpenJDK to a version that closes this security gap.