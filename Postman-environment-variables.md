# Environment variables

The following table lists the environment variables used by the Postman test collection. The tests are designed to use a **testUser** to test access by account type.


| Variable | Initial Value |
+--------+-----------+
| host | (URL of host.  No trailing slash. Ex: `http://192.168.100.100` |
| token | (N/A) assigned by tests |
| testMessage | (User defined text for use in logger tests) |
| testUser | (a user account to use for the test run) |
| testUserPW | (the password for **testUser** |
| TestPassword |  |
| InvalidToken_Format | (a string that does not match a valid token. Ex: `XXXXXXXXXX_XXXXXX`)
| InvalidToken_Value | (a correctly formatted token string that is not a real token. Ex: `00000000_0000_0000_0000_000000000000` |
| systemAdminUser | (A system admin account to use for validating test results) |
| systemAdminPW | (The password for **systemAdminUser** |
| textTextMsgDest | (The phone number to send test text messages to) |