# Rules

## Data model:

The rules read from Pi-hole's database, not the web UI, so this section uses the database names.

Pi-hole's web UI shows fields with its own names, like "Time", but the database stores them under different names and formats. For example, Time is `timestamp` and is stored as Unix time, not a clock time.

I checked the actual structure with Pi-hole's built-in SQLite:

`sudo pihole-FTL sqlite3 /etc/pihole/pihole-FTL.db ".schema queries"`

queries is a view, not a table. The raw data is in `query_storage`, and the view joins in the readable domain and client values.

`queries(id, timestamp, type, status, domain, client, forward, additional_info, reply_type, reply_time, dnssec, list_id, ede)`

Decided will be using for our datamodel:`timestamp, type, domain, client, reply_type, status`. Almost went with just the first four, because thought they would be enough for the rules. `reply_type`and `status`are important because we need to see NXDOMAIN and if Pi blocked a DNS-query.
