Input:
- /app/access.log

Task:
Parse the Apache access log.

Output:
Create /app/report.json containing exactly these fields:

{
  "total_requests": integer,
  "unique_ips": integer,
  "top_path": string
}

Definitions:
- total_requests = number of log entries
- unique_ips = number of distinct client IP addresses
- top_path = request path appearing most frequently