Incident Summary

An investigation was conducted to identify failed authentication attempts on a Linux system using standard log analysis techniques.

Detection

Authentication logs located at /var/log/auth.log and system authentication failure tracking tools (faillog) were reviewed following simulated failed login attempts.

Analysis

While authentication failures were generated during testing, no failed login records were written to authentication logs. This was identified as a limitation of the Windows Subsystem for Linux (WSL) environment, which is not normal for Linux PAM logging behaviour.

Impact

No unauthorised access occurred. However, the absence of complete authentication logging highlights the importance of understanding platform-specific limitations when monitoring security events.

Mitigation

In production environments, mitigations would include ensuring full authentication logging is enabled, deploying centralised logging solutions, and validating log coverage during system setup.
