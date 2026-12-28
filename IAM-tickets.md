## Identity and Access Tickets

Contents: 
1. Locked out of Windows and Microsoft 365 after password change

2. Password Reset + MFA Re-Registration




# Ticket 1: Locked out of Windows and Microsoft 365 after password change
<img width="931" height="522" alt="image" src="https://github.com/user-attachments/assets/d02dbeb6-a47c-45c4-ac83-cd34c8f40dc8" />

### Internal Note: 
User is locked out of Windows laptop and Microsoft 365 following a password reset, with Outlook credential prompts.

Initial checks:
- Checked Active directory / entra id account status: Account shown as locked out

Unlocked user account in admin portal 

Verified account is enabled and no MFA blocks are active

Next steps:

Instruct user to temporarily disable mobile device connectivity to prevent immediate re-lockout

connect laptop to wi-fi and sign into windows using the key icon + new password

Guide user through clearing stale Office / Outlook entries in windows credential manager and re-authenticating m365

Waiting on customer confirmation

### Reply to Customer: 

<img width="897" height="507" alt="image" src="https://github.com/user-attachments/assets/83016ebf-7858-422b-b11e-996a6f2c03a2" />

# Ticket 2: Password Reset + MFA Re-registration

<img width="596" height="251" alt="image" src="https://github.com/user-attachments/assets/e5b7d0f7-4df2-4616-a7ff-81cc92f7cbb3" />

## Internal Note
- Verified user identity
- Performed AD password reset, enforced change on next login
- Triggered MFA re-registration in Entra ID due to mobile device

## Reply to Customer:

<img width="610" height="573" alt="image" src="https://github.com/user-attachments/assets/e7add65a-6572-4af9-9661-22e074ce26a0" />

