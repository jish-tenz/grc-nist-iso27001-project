# AWS access control lab

A personal lab that tests three controls from my simulated GRC project. The AWS account is mine and has no connection to the fictional company.

**Date:** 31 December 2026 (Sydney time)

## Key finding

**A removed user kept working access through a console session that was already open.** AWS Settings blocked the user within about 2 minutes. The open session could still view IAM roles 31 minutes after removal, when testing stopped.

## Results

| Control | Test | Result |
| --- | --- | --- |
| 8.5 Secure authentication | Sign in as the owner in a private window | **Pass:** AWS asked for an MFA code |
| 5.18 Access rights | Open the project in AWS Settings after removal | **Pass:** access was refused |
| 5.18 Access rights | Use an open console session after removal | **Fail:** the session still worked |
| 8.15 Logging | Find the role views in CloudTrail | **Pass:** two ListRoles events were recorded |

## Timeline

| Time | Event |
| --- | --- |
| 8:42 PM | The test user has access to the project |
| 8:51 PM | The owner removes the test user |
| 8:53 PM | AWS Settings refuses access |
| 8:54 PM | The open console session still loads |
| 8:56 PM | The session can still list 12 IAM roles, and CloudTrail records it |
| 9:04 PM | The roles page still loads |
| 9:22 PM | The roles page still loads, and testing stops |

## Risk

A person who has left could keep viewing company systems until their session ends. Removing them from a user list does not prove that they are locked out.

## Recommendation

1. Remove the user and end their active sessions at the same time.
2. Test that both new sign-ins and open sessions are blocked.
3. Check the logs for activity after the removal time.
4. Keep the evidence with the leaver record.

I added the session step to the access control policy in the [ISMS documents](../02_ISO27001_ISMS_Documents.pdf).

## Evidence

**1. MFA is registered**

![MFA device registered](01-mfa-enabled.png)

**2. MFA code is required at sign-in**

![MFA code prompt](08-mfa-code-required.png)

**3. The test user has access before removal**

![Test user has access](02-leaver-has-access.png)

**4. The test user is removed**

![One member left](03-leaver-removed.png)

**5. AWS Settings refuses access**

![Access refused](04-leaver-no-access.png)

**6. The open console session still loads**

![Console still loads](05-console-still-opens.png)

**7. The session can still list IAM roles**

![IAM roles visible](06-leaver-still-reads-iam.png)

**8. CloudTrail records the role views**

![CloudTrail events](07-cloudtrail-listroles.png)

**9. The session still works 31 minutes after removal**

![Still active](09-still-active-after-31-min.png)

## Limitations

- This was one test, with one user, in one type of AWS account. Other account types may behave differently.
- Only viewing was tested. The lab does not show whether the user could still make changes.
- The session was still active when testing stopped, so its full length is unknown.
- CloudTrail shows user IDs instead of names. The ListRoles ID differs from the one on activity I believe was mine as owner, and the times match the test user's screenshots.
- The project log was not checked for the removal event itself.

Private details are covered in the screenshots. I did the lab with step-by-step guidance from AI (Claude), which also helped write this page.
