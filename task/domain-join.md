# Domain Join Process

## Scenario

A newly provisioned workstation needs to be added to the company domain.

## Steps

1. Verify network connectivity to the Domain Controller
2. Confirm the client DNS points to the Domain Controller
3. Open System Properties on the client machine
4. Select **Change settings** and join the domain
5. Enter domain admin credentials when prompted
6. Restart the machine
7. Verify domain login works after reboot

## Troubleshooting Notes

- Ensure time synchronization between client and server
- Confirm DNS is configured correctly
- Verify the client can reach the Domain Controller by hostname and IP
- Check firewall settings if the join fails

## Outcome

The workstation is successfully joined to the domain and ready for user login.