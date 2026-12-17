
# Rules

## Data model

The rules read from Pi-hole's database, not the web UI, so this section uses the database names.

Pi-hole's web UI shows fields with its own names, like "Time", but the database stores them under different names and formats. For example, Time is timestamp and is stored as Unix time, not a clock time.

I checked the actual structure with Pi-hole's built-in SQLite:

`sudo pihole-FTL sqlite3 /etc/pihole/pihole-FTL.db ".schema queries"`

queries is a view, not a table. The raw data is in query_storage, and the view joins in the readable domain and client values.

queries(id, timestamp, type, status, domain, client, forward, additional_info, reply_type, reply_time, dnssec, list_id, ede)

Decided will be using for our datamodel: timestamp, type, domain, client, reply_type, status. Almost went with just the first four, because thought they would be enough for the rules. reply_type and status are important because we need to see NXDOMAIN and if Pi blocked a DNS-query.

The fields used by the rules are stored as integers: timestamp, type, status and reply_type. Their meanings are listed on Pi-hole's Query Database documentation page: https://docs.pi-hole.net/database/query-database/

For example, reply_type 1 = NODATA and reply_type 2 = NXDOMAIN.

I verified the NXDOMAIN mapping with a test. I queried a domain that does not exist with dig randompandom111.com, first on the Pi and then on the Mac. Both returned NXDOMAIN. Then I looked up the rows in the database:

`select client, reply_type, status from queries where domain = 'randompandom111.com';`

Both rows had reply_type 2, which confirms the mapping.

- The Pi's own query had client 192.168.10.59 and status 2 (forwarded to Cloudflare).
- The Mac's query had client 192.168.10.183 and status 3 (answered from cache).

Pi-hole makes reverse queries to find the hostname for a clients IP address, unless it already knows the name. Home network addresses are private, so public DNS has no names for them, and many of these lookups get reply_type 2 (NXDOMAIN).

These queries come from the Pi itself, so their client is 192.168.10.59. If the rules counted them, the Pi would look like an infected device with many NXDOMAIN replies. To avoid these false alarms, the rules exclude queries where client is 192.168.10.59. 127.0.0.1 is also the Pi itself (localhost), but i kept it in for now.

## Rule 1: NXDOMAIN spike

This rule needs to see how many NXDOMAIN attempts come from each device currently. reply_type 2 = NXDOMAIN in the pi-hole db.

`select client, count(*) from queries where reply_type = 2 and client != '192.168.10.59' group by client; `

| client               | NXDOMAIN |
| -------------------- | -------- |
| 127.0.0.1            | 186      |
| 192.168.10.179       | 110      |
| 192.168.10.183 (mac) | 4411     |
| 192.168.10.21        | 265      |

This is alot. So i checked what the mac is actually asking:

`select domain, count(*) as n from queries where reply_type = 2 and client = '192.168.10.183' group by domain order by n desc limit 10;`

Macs top ten NXDOMAINS are mask.icloud.com, in-addr.arpa, _dns-sd._udp + similar ones. Top 10 covers 4164 of the 4411.

Checked the domains from the internet: https://developer.apple.com/icloud/prepare-your-network-for-icloud-private-relay/

None of it looks like malware, its normal os noise. mask.icloud.com is pi-hole blocking icloud private relay on purpose so the mac cant bypass it. in-addr.arpa is reverse lookups, the mac asks its own name. _dns-sd._udp is just mac searching for nearby devices on the network.

So just counting NXDOMAINs per day doesnt work as a rule. The noise has to be filtered out first, then look at bursts (lots of NXDOMAINs in a short time).
