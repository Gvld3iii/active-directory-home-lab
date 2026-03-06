# Account Lockout Troubleshooting

## Scenario

A user reports they are locked out of their account and cannot access email or their workstation.

## Steps

1. Confirm the account lockout status in Active Directory
2. Unlock the user account
3. Ask whether the user recently changed their password
4. Check for saved credentials on:
   - Outlook
   - Mobile devices
   - Remote desktop sessions
   - Mapped drives
5. Reset password if needed
6. Have the user test login again
7. Monitor for repeated lockouts

## Common Causes

- Expired saved credentials
- Incorrect password cached on mobile device
- Multiple failed attempts on another workstation
- Background service using outdated credentials

## Outcome

The account is unlocked and the underlying cause is identified to prevent repeat lockouts.