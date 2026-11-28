# Keychain and saved passwords

| Field | Detail |
| --- | --- |
| Article ID | HD-MAC-003 |
| Product | macOS Keychain and FileVault sign-in |
| Tier | 1 for a password the user knows. Device management if FileVault recovery is required |
| Last reviewed | 2026-11-28 |

## Summary

A Keychain prompt means macOS is trying to use a saved secret whose copy no longer matches. Resetting the login keychain deletes saved passwords for that account on this Mac. It does not reset the Mac sign-in password, and it is not the first step. Do not delete the System keychain.

## Symptoms

- macOS keeps asking for the "login" keychain password, or for an old account password.
- Mail, Wi-Fi, or a browser asks for a password the user just changed.
- After a password reset done by an administrator, the Mac signs in and then Keychain Access prompts on every app.
- The user says the Mac password is wrong. That may be the account password or FileVault, which is a different problem from a keychain prompt. Read the screen.

## Likely causes

- The account password was reset by an administrator, so the login keychain (which was wrapped with the old password) no longer unlocks automatically.
- A single saved item (mail, Wi-Fi, a web form) has the old secret. The rest of the keychain is fine.
- iCloud Keychain is trying to sync a password the user changed on another device.
- The user is entering the Apple ID password at a Mac sign-in prompt, or the reverse.

## Gather first

- The title of the dialog. "login" keychain, a specific app, or FileVault are different fixes.
- Whether an administrator reset this Mac password today, or the user changed it themselves on this Mac. A self-service change on the Mac usually updates the login keychain. An admin reset often does not.
- Whether they know the previous password. If they know it, the keychain can usually be unlocked once and updated. If they do not, the stored items in that keychain cannot be decrypted. That is expected. Tell them before you create a new keychain.

## Resolution

### One website or one app

If only mail or one browser login fails, update that password in the app. You do not need Keychain Access. When the app offers to update the keychain item, accept it.

In **Keychain Access** (Applications > Utilities), search for the app or the site, and delete only that item if it is stuck on the old secret. The next launch will ask for the new password and can save it. Do not delete a certificate you do not recognize just because it looks old. Certificates in the System keychain are often from management or from a VPN. Escalating a certificate is better than deleting it.

### The login keychain wants the old Mac password

Apple's article says the login keychain password normally matches the Mac user password. After an administrator resets the account password, they differ, and macOS asks for the keychain password.

If the user knows the previous Mac password, have them type that at the prompt. That is the unlock Apple recommends. If that password does not unlock the keychain, Apple says the keychain can reset on its own. Stop and tell the user that saved passwords on this Mac may already be gone. Do not also run a manual reset in the same minute.

If they do not know the old password, the stored items cannot be decrypted. Resetting the default keychain deletes the passwords saved in it. Apple's article says to do that reset only when you mean to. Get an explicit yes, then:

1. Open Keychain Access.
2. Choose **Keychain Access > Settings**.
3. Click **Reset Default Keychains**.
4. Log out and back in so the new login keychain is created with the current account password.

Saved Wi-Fi passwords, mail passwords, and web passwords that lived only in the old keychain are gone. iCloud Keychain, if they use it and can still approve it from another device, may bring some of those back. Do not promise that it will.

Do not remove files under `~/Library/Keychains` in Finder as a shortcut. Use the Keychain Access command so the default keychain is recreated correctly.

### FileVault and account password

If the Mac is at a FileVault boot prompt and the password fails, Keychain Access is not available yet because the disk is locked. The recovery key or the organization that escrowed it is the path. You do not bypass FileVault. If your MDM shows a recovery key, retrieve it through that console, read it to the user on a verified call, and do not type it into the ticket. After the disk unlocks, follow the keychain steps above if the login keychain is still out of date.

### Apple ID prompts

An Apple ID password prompt is not fixed by resetting the login keychain. Confirm which Apple ID is signed in under **System Settings > Apple ID** (wording is **Apple Account** on newer macOS). If the user changed that password on the web, they type the new one here. If they cannot, they use Apple's account recovery. You cannot reset an Apple ID from Keychain Access, and you should not ask them to tell you the password.

## Verify the fix

- The prompt that started the call does not return after one sign-out and sign-in.
- If you reset the default keychain, the user has signed into mail or Wi-Fi once and saved the new secret, and they understand older saved passwords on this Mac are gone.
- You did not delete the System keychain and you did not put a recovery key in the ticket.

## Escalation criteria

- FileVault is on and neither the user password nor an escrowed recovery key is available. Data on the disk is not something the desk can promise to save.
- The prompt is for a certificate or a management profile. Send the certificate name to the Mac management owner.
- Keychain Access itself will not open, or the disk is reporting errors. See [Mac basics](mac-basics.md) and stop resetting keychains on failing storage.
- The user thinks someone else changed their password. Treat that as [phishing report handling](../security/phishing-report-handling.md) plus this article. Resetting a keychain does not revoke a stolen Apple ID session.

## What to tell the customer

"This prompt is the Mac's saved-password store, not a new account. If you know the old computer password, we can unlock the store and match it to the new password. If you do not, the only option is a new store, and the passwords saved on this Mac are lost. I will not do that unless you say yes."

## Related articles

- [Mac basics](mac-basics.md)
- [Mac network](mac-network.md)
- [Password reset](../accounts-access/password-reset.md)
- [Phishing report handling](../security/phishing-report-handling.md)

## References

- [What is Keychain Access](https://support.apple.com/guide/keychain-access/what-is-keychain-access-kyca1083/mac)
- [If you need to update your keychain password on Mac](https://support.apple.com/guide/keychain-access/if-you-need-to-update-your-keychain-password-kyca2429/mac)
