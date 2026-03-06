# Password Reset and Account Unlock

## Scenario

A user is unable to log in after multiple failed password attempts and needs their password reset.

## Steps

1. Open Active Directory Users and Computers
2. Search for the affected user account
3. Right-click the user and select **Reset Password**
4. Enter a temporary password
5. Select **Unlock the user's account** if the account is locked
6. Require password change at next logon if appropriate
7. Confirm the user can sign in successfully

## Troubleshooting Notes

- Verify the correct username before resetting
- Check whether the account is disabled in addition to locked
- Ask the user to confirm they are logging into the domain, not a local account
- If the user still cannot log in, verify workstation connectivity to the domain

## Outcome

The user regains access to their account and can resume work.