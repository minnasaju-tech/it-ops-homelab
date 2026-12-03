# SOP-001 – Password Reset with Identity Verification

**Owner:** Lakeview Logistics IT Service Desk

**Applies to:** Active Directory and Microsoft Entra ID user accounts

**Last updated:** December 2026

## Purpose
Reset user passwords quickly while making sure the request comes from the real account owner. Password resets are a common target for social engineering, so identity verification is mandatory – no exceptions.

## When to use
- User is locked out or has forgotten their password
- Password has expired and the user can't change it themselves

## Procedure

### 1. Log the request
- Create a ticket (category: Access / Password reset) before taking action.
- Record how the request came in: phone, email, walk-up, or ticket portal.

### 2. Verify identity (mandatory)
Use **at least one** of these approved methods:
- **Call back** the user on the phone number listed in the company directory – never a number the caller provides.
- **In person** with a valid company ID badge.
- **Manager confirmation** – the user's manager confirms the request through a verified channel.

Do **not** verify using details the caller can easily find or volunteers (job title, email address, office location).

### 3. If verification fails
- Do not reset the password. Politely explain the policy protects their account.
- Document the attempt in the ticket.
- If the request seems suspicious (pressure, urgency, claims to be an executive), notify the IT Security team.

### 4. Check the account
- In **Active Directory Users and Computers** (or **Entra admin center**), check whether the account is **locked**, **disabled**, or **expired**.
- A disabled account is **not** a password issue – escalate per the offboarding/access process.

### 5. Reset the password
- **Active Directory:** right-click the user → **Reset Password** → set a temporary password → tick **User must change password at next logon** → tick **Unlock the user's account** if locked.
- **Entra ID (cloud-only users):** Users → select user → **Reset password**.
- Where available, guide the user to **Self-Service Password Reset (SSPR)** next time.

### 6. Deliver the temporary password securely
- Share it **verbally** on the verified call or in person.
- **Never** send passwords by email or chat, and never write them in the ticket.

### 7. Confirm and close
- Stay with the user until they sign in and set a new password.
- If they have a new phone or MFA isn't working, follow the MFA re-registration process.
- Document in the ticket: **verification method used**, actions taken, and outcome. Close the ticket.

## Security notes
- Repeated reset requests for the same account in a short time → flag to IT Security.
- Never share or reuse temporary passwords.
