# Snort Testing and Evaluation

## 1. Testing Objectives

The testing process was conducted to verify that Snort was correctly configured, custom detection rules were functioning, and alerts could be generated in real time within an isolated virtual network.

## 2. Configuration Validation

| Parameter | Result | Status |
|---|---|---|
| Total rules loaded | 222 | Pass |
| Custom rules loaded | 3 | Pass |
| Configuration warnings | 0 | Pass |
| Network connectivity | Successful | Pass |
| Monitoring interface | enp0s8 | Pass |

## 3. Custom Detection Rule Testing

| Test ID | Detection Rule | SID | Actual Result | Status |
|---|---|---|---|---|
| DT01 | ICMP Traffic Detection | 1000001 | 8 ICMP alerts generated | Pass |
| DT02 | TCP SYN Traffic Detection | 1000002 | TCP SYN alert generated | Pass |
| DT03 | HTTP Test URI Detection | 1000003 | HTTP URI alert generated | Pass |

All three custom detection rules successfully generated alerts in real time.

## 4. Baseline Traffic Testing

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| BT01 | Idle network | No custom alerts | No custom alerts | Pass |
| BT02 | Normal ICMP traffic | 8 ICMP alerts | 8 ICMP alerts | Pass |
| BT03 | Normal HTTP request | TCP SYN alert only | TCP SYN alert only | Pass |
| BT04 | Specific HTTP URI request | TCP SYN and HTTP URI alerts | Both alerts generated | Pass |

All four baseline test cases passed successfully.

## 5. Problems Encountered and Solutions

| Problem | Solution | Status |
|---|---|---|
| Real-time alerts were delayed | Reduced DAQ batch size from 64 to 1 | Resolved in testing |
| HTTP requests did not generate alerts | Explicitly bound TCP port 8080 to the HTTP inspector | Resolved |
| Snort occasionally became stuck during shutdown | Terminated the process using another terminal | Temporary workaround |

## 6. System Evaluation

The testing results demonstrate that Snort successfully monitors network traffic and generates alerts based on the configured detection rules. All three custom rules and four baseline test cases passed.

However, the ICMP and TCP SYN rules also generate alerts during legitimate network activities. This indicates that further rule refinement is necessary to distinguish suspicious behaviour from normal traffic and reduce unnecessary alerts.

## 7. Limitations

- ICMP and TCP SYN alerts do not necessarily indicate malicious activity.
- HTTP detection is limited to the configured test URI.
- Snort occasionally experiences shutdown delays.
- Testing was conducted within an isolated virtual network.
- Detection performance under heavy network traffic was not evaluated.

## 8. Conclusion

The Snort IDS successfully achieved its intended functional detection objectives. The system demonstrated real-time ICMP, TCP SYN and HTTP URI detection using custom rules. Further improvements could include more selective detection
