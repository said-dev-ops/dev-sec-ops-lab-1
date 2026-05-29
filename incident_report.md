# Incident Report — SQL Injection Attack

## Timeline
- 21:16:24 — First WAF_BLOCK alert detected from 127.0.0.1
- 21:16:24 to 21:16:25 — 29 HIGH severity WAF_BLOCK events (HTTP 400)
- 21:16:30 to 21:16:32 — RATE_LIMIT_EXCEEDED triggered (HTTP 429, count: 30)
- 21:16:XX — App stopped, SECRET_KEY rotated, app restarted

## Attacker Details
- Source IP: 127.0.0.1 (simulated — real scenario: 203.0.113.42)
- Target endpoint: /api/demo
- Attack type: Automated SQL injection via GET parameter q
- Volume: 50 requests in under 10 seconds

## Actions Taken
1. Identified attacker IP from structured WAF_BLOCK logs
2. IP block command (Linux): sudo iptables -I INPUT -s 203.0.113.42 -j DROP
   (Windows: block via Windows Firewall or cloud security group)
3. Generated new SECRET_KEY using secrets.token_hex(32)
4. Restarted the application to apply the new key

## IOCs (Indicators of Compromise)
- Rule triggered: WAF-001 (SQL Injection)
- Payload: SELECT * FROM users WHERE id=1
- Request rate: ~50 req/10sec from single IP
- HTTP responses: 400 (WAF block) then 429 (rate limit)
- Affected path: /api/demo

## Post-Mortem Recommendations
1. Lower rate limit on /login to 5 requests/minute
2. Auto-block any IP that triggers WAF_BLOCK more than 10 times
3. Set up real-time alerting when HIGH severity events exceed threshold
4. Add CAPTCHA on /login after 3 failed attempts
5. Forward WAF logs to a SIEM (Splunk/Elastic) for centralized monitoring