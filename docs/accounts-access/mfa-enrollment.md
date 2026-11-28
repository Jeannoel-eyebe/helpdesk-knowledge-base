# Enroll or replace MFA

| Field | Detail |
| --- | --- |
| Article ID | HD-ACC-002 |
| Product | Microsoft Entra ID multifactor authentication, Microsoft Authenticator, Temporary Access Pass |
| Tier | 1 for a guided registration. Identity team for a break-glass or admin account |
| Last reviewed | 2026-11-28 |

## Summary

Help the user register a second factor, or replace one they lost, without turning MFA off. The supported break-glass for a lost factor is a Temporary Access Pass (TAP) or another method your tenant already allows. An unexpected MFA prompt is a security event, not a cue to tap Approve.

## Symptoms

- A new hire reaches the "more information required" page and does not know how to add the app.
- The user has a new phone and the old authenticator entries are gone.
- Sign-in says the request was denied, expired, or sent to a device they do not have.
- The user received an approval prompt they did not start.

## Likely causes

- No methods are registered, or the only method is SMS to an old number.
- The Authenticator app was reinstalled and the account inside the app was not added again. Reinstalling the app does not restore push registrations.
- The phone's clock is wrong, so a time-based code does not match.
- The tenant requires a specific method (for example the Microsoft Authenticator app) and the user is trying SMS only.
- The prompt is not legitimate. MFA fatigue relies on people approving a prompt to make it stop.

## Gather first

- UPN, and whether this is the user's own phone or a shared device. Do not enroll MFA on a shared kiosk account unless the ticket is for that kiosk and your process allows it.
- Which methods the account already has. In Entra ID, open the user and view **Authentication methods**. Do not delete the last working method until a new one has been tested.
- Whether the user can receive a phone call or SMS at a number already on the account. That is often part of identity proofing.
- If they say prompts appear when they are not signing in, stop the enrollment script and treat it as suspicious. Note the time and whether they approved any of them.

## Resolution

### Unexpected prompts

Tell the user to deny the prompt or to choose "No, it's not me" if that option is shown. Do not reset the password in a loop while prompts continue. Revoke sessions only if you are allowed to, then escalate to security with the time, UPN, and whether any prompt was approved. Pair this with [phishing report handling](../security/phishing-report-handling.md) if they also entered a password on a site.

### Register from a security info page

For a user who can still sign in with an existing method, send them to the security info page while you stay on the line:

- `https://mysignins.microsoft.com/security-info`
- `https://aka.ms/mfasetup` redirects to the same registration experience

They add **Microsoft Authenticator** (or the method your tenant requires), scan the QR code with the phone, and approve the test notification. Ask them to add a second method if policy allows, so the next phone replacement is not an outage. They should store that backup the way your security team recommends. Do not tell them to photograph the QR code and email it.

The phone needs the current Microsoft Authenticator app from the Apple App Store or Google Play, not a similarly named app. The phone's date and time should be set automatically.

### User cannot sign in at all

You cannot hand them a QR code until they can pass the prompt that is blocking them. Use a Temporary Access Pass if your role includes Authentication Policy Administrator, Privileged Authentication Administrator, or a custom role your tenant delegated for TAP.

In the Entra admin center, open the user, **Authentication methods**, **Add authentication method**, and choose **Temporary Access Pass**. The lifetime, length, and whether it is one-time are set by the authentication methods policy. Read the expiry the portal shows. Do not assume a default duration.

Give the TAP to the user through the same verified channel you would use for a temporary password. They sign in with their password plus the TAP, open the security info page, register Authenticator, and prove a push or code works. Then delete the TAP, or let it expire on the short lifetime you created. Do not leave a multi-use TAP in place as a convenience.

If TAP is not enabled in the tenant, do not invent a bypass. Escalate to identity with the UPN and the methods still listed on the account. Removing the last method is an identity-team change in many organizations because it is easy to do to the wrong person.

### New phone, old methods still listed

1. Confirm identity.
2. Have the user register the new phone while a remaining method still works, if any method remains.
3. After the new method succeeds, remove the lost phone's method from **Authentication methods**. Removing it first strands the user.
4. Ask whether SMS or voice to the old number should be removed too.

### Codes from the app fail

Compare the phone clock with a known source. A manual clock that is off by a minute will make TOTP codes fail while push might still work. Set date and time to automatic, then try a fresh code. Do not turn MFA off to "test."

## Verify the fix

- The user signs out and signs back in to `https://portal.office.com` (or the app they actually needed) and completes the new factor without the TAP.
- Entra ID shows the new method on the account.
- If you created a TAP, it is deleted or already expired, and you did not record the TAP value in the ticket.
- The user can say which device will receive the next prompt.

## Escalation criteria

- The account is an administrator, a break-glass account, or a service account.
- You cannot issue a TAP and no existing method works.
- Prompts continue after a method was replaced, or the user approved a prompt they did not start.
- Registration fails with a tenant error (policy blocking the method, or "your organization requires more information" that loops). Capture the full text and the time.
- Many users cannot complete MFA at the same time. Check the Microsoft 365 service health page you are allowed to view before you re-enroll people one by one.

## What to tell the customer

"MFA stays on. I will help you add the authenticator on the new phone and remove the old one only after the new one works. If a prompt appears and you are not signing in, deny it and call us. I will not turn MFA off, and I will not put the temporary pass in the ticket."

## Related articles

- [Password reset](password-reset.md)
- [Account lockout](account-lockout.md)
- [Phishing report handling](../security/phishing-report-handling.md)
- [Lost or stolen device](../security/lost-device.md)

## References

- [Microsoft Authenticator and registration](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-getstarted)
- [Temporary Access Pass](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass)
- [Security info registration](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-default-enablement)
