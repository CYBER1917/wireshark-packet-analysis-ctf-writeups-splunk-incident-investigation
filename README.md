# wireshark-packet-analysis-ctf-writeups-splunk-incident-investigation
Documented security incident analysis lab demonstrating log analysis, threat identification, and defensive security skills using Splunk and firewall data. 

## Challenge

What problem were you solving or what were you learning? 

- The goal of this lab was to analyze network and firewall logs to determine whether suspicious activity represented a potential security incident. I wanted to practice identifiying indicators of compromise, correlating events, and applying a structured investigation process similar to what a SOC analyst would do.

## Approach

How did you tackle this? List your methodology:
1. Loaded firewall and network logs into Splunk
2. Ran searches to identify unusual traffic patterns and repeated connection attempts
3. Investigated source and destination IPs for malicious behavior
4. Correlated events across multiple log sources to vaildate findings
5. Document patterns, anomalies, and potential threat indicators
6. Summarized conclusions and lessons learned

## Tools Used 

- Wireshark
- Python
- NIST Cybersecurity Framework
- Splunk

## Key Findings

What did you discover or accomplish? Use specifics and numbers.

- Identified repeated connection attempts from a suspicious external IP
- Detected unusual traffic patterns that did not match normal baseline behavior
- Correlated events across multiple logs to confirm the activity was not random
- Determined the likehood of malicious intent based on frequency, timing, and event type
- Gained insight into how attackers probe networks before attempting exploitation

## What I Learned 

What skills did you develop? What would you do differently?

- How to use Splunk more effectively for threat hunting and log analysis
- How to structure an incident from initial alert to conclusion
- The importance of correlating multiple data sources instead of relying on a single log
- How to document findings clearly so others can understand my reasoning
  
## Screenshots

## References

- Splunk documentation
- Course materials from CYBER I
- MITRE ATT&CK framework 
- (Link)
