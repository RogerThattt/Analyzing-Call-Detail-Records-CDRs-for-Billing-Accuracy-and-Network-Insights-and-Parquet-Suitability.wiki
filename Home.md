Analytical Queries:

"Calculate total voice call duration per subscriber for monthly billing."
"Identify the top 10 busiest cell towers by data volume in the last 24 hours."
"Find the average call duration for international roaming calls that were dropped."
"Count the number of unique subscribers who made a call longer than 1 hour yesterday."


Parquet Suitability for this Use Case:

Columnar Access for Billing: For the billing query ("total voice call duration per subscriber"), the system only needs to read calling_party_number (or imsi), call_type, and duration_seconds. Parquet allows efficient access to just these columns, ignoring all others like called_party_number, cell_tower_id, etc., which would be read in a row-oriented format.

sql
-- Example query
SELECT
    imsi,
    SUM(duration_seconds) AS total_voice_duration
FROM
    cdr_table_parquet
WHERE
    call_type = 'VOICE'
    AND call_start_timestamp >= '2024-01-01' AND call_start_timestamp < '2024-02-01'
GROUP BY
    imsi;
In this query, Parquet's columnar nature means only imsi, duration_seconds, call_type, and call_start_timestamp columns are scanned.

Efficient Aggregations: Analytical queries often involve aggregations (SUM, AVG, COUNT, MAX, MIN). Columnar storage makes these operations faster because all the data for a column is contiguous in memory once read.

Compression Savings: Columns like call_type, call_result, and roaming_status will have very few unique values and compress extremely well. Even cell_tower_id_start will have many repeating values. This significantly reduces the storage footprint for billions of records.

Predicate Pushdown for Network Insights: When analyzing "top 10 busiest cell towers by data volume in the last 24 hours," filters on call_start_timestamp and call_type = 'DATA' can leverage Parquet's metadata to skip reading large portions of the data that don't fall within the last 24 hours or aren't data calls.

Schema Evolution: If the network team decides to add a new field to CDRs, like network_technology (e.g., "4G", "5G"), Parquet tables can accommodate this new column without requiring a full rewrite of historical data. Older records will simply have a null value for the new column.

By storing CDRs in Parquet, the telecom company can perform these complex analytical queries much faster and more cost-effectively than with row-oriented formats, enabling quicker insights for billing, fraud detection, network planning, and customer experience improvement.
