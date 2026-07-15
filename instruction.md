Read the Apache access log located at /app/access.log.

Generate a JSON report and save it to:

/app/report.json

The report must contain exactly these fields:

- total_requests
- unique_ips
- top_path

Success criteria:

1. Count every request in the log and write the value to total_requests.
2. Count the number of unique client IP addresses and write the value to unique_ips.
3. Determine the most frequently requested path and write it to top_path.
4. Save the report as valid JSON to /app/report.json.