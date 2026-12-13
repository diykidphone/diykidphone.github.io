# DIYKidPhone: Kid-Safe Smartphone on a Regular Pixel

A step-by-step build for a locked-down smartphone for your child — no special "kid phone," no carrier add-on, and no required subscription. It uses a regular Google Pixel, the privacy-focused GrapheneOS operating system, TimeLimit.io for screen-time limits and lockdown, and NextDNS for web filtering. You set it up once.

> **What it costs:** The core setup — **GrapheneOS + TimeLimit.io + NextDNS** — has no subscription fee (NextDNS's free tier covers light use; very heavy use may need its paid plan). **Ever Accountable is an optional paid add-on (a monthly subscription)** for parents who want accountability reports and screenshots. If you don't want it, skip it — the rest of the build works without it.

**Tested on:** Google Pixel 10a running the latest GrapheneOS release, December 2026 — in daily use by my child. Ever Accountable and TimeLimit.io were the current releases from the Play Store and F-Droid at the time. *(Menus change over time — if something looks different, follow the intent of the step.)*

## How the build works

- **Owner profile** — yours. Used only for setup, updates, and recovery. The child never uses it.
- **Child profile** — the child's everyday profile, with approved apps only.
- **Ever Accountable** *(optional, paid monthly subscription)* — accountability reporting and screenshots, sent to you or an accountability partner.
- **TimeLimit.io** — screen-time and app limits, plus blocking the Settings app so the child can't undo anything.
- **NextDNS** — web filtering set once as the phone's Private DNS.
- **Google Play (sandboxed)** — installed only in the child profile, and only needed if you use Ever Accountable (or other Play Store apps).

> **Order matters:** follow the sections in order. All apps are installed first, and the lockdown steps come last.

> **Heads-up:** GrapheneOS has no built-in parental controls, screen-time limits, or content filtering. The protection comes from combining the pieces above. Test everything (Section 13) before handing the phone over.

## What you need

- A supported Google Pixel that is factory-unlocked (not carrier-locked)
- USB-C cable
- A computer with a Chromium-based browser that supports WebUSB
- Phone battery charged to at least 50%
- A backup of anything important on the phone — installing GrapheneOS wipes it
- A Google account just for app installs (not your personal account) — only needed if you use Ever Accountable or other Play Store apps
- A NextDNS account (free tier available)
- *Optional:* an Ever Accountable account (paid monthly subscription)

## Apps used

| App | Source | Purpose |
|---|---|---|
| F-Droid | Official F-Droid website | Used to install TimeLimit.io (blocked afterward) |
| TimeLimit.io | F-Droid | Screen-time/app limits and Settings lockdown |
| Ever Accountable *(optional, paid)* | Play Store | Accountability reports and screenshots |
| Vanadium | Built into GrapheneOS | The child's web browser |

Other apps your child needs (school, music, etc.) can be installed while you're still in the child profile setup (before Section 11), or added later using Section 15, *When adding a new app*.

---

## 1. Install GrapheneOS

### Prepare the Pixel

1. Start the phone on stock Android and connect to Wi-Fi.
2. Open **Settings → About phone**.
3. Tap **Build number** 7 times to enable Developer options.
4. Go back to **Settings → System → Developer options**.
5. Turn on **OEM unlocking**.
6. Turn on **USB debugging** if the web installer asks for it.

> **Stop if OEM unlocking is grayed out.** The phone may be carrier-locked, not yet eligible, or not suitable for GrapheneOS.

### Use the GrapheneOS web installer

1. On the computer, open the official GrapheneOS web installer.
2. Connect the Pixel by USB and follow the installer's steps.
3. Boot the Pixel into the bootloader when instructed.
4. Unlock the bootloader when instructed.
5. Let the installer download and flash GrapheneOS.
6. When the installer says to lock the bootloader, lock it.
7. Let the phone boot into GrapheneOS.

### Confirm the install

- The phone boots normally.
- You see the **yellow** "alternate operating system" warning at boot.
- You do **not** see the **orange** unlocked-bootloader warning.
- In **Settings → System → Developer options**, OEM unlocking is **off**.

You'll set the Owner PIN in the next section.

> **Do not leave the bootloader unlocked.**

---

## 2. Set up the Owner (parent) profile

The Owner profile is the parent/admin profile. Use it for system-level setup, creating the child profile, emergency recovery, and managing settings. **Never use it as the child's daily profile.**

1. Open **Settings → Security & privacy** and set a strong PIN or password. Do not share it with your child.
2. Open **Settings → System → System update**, install any updates, and reboot if asked.
3. Keep the Owner profile minimal. Suggested apps: GrapheneOS Apps, Vanadium, Settings, Phone/SMS. Ever Accountable and TimeLimit.io are not needed in Owner unless you want them there.

---

## 3. Create the child profile

1. In Owner, open **Settings → System → Multiple users**.
2. Turn on **Use multiple users** if needed.
3. Tap **Add user** and name it (for example "Child", "Kid", or your child's first name).
4. Choose whether the child profile can use **phone calls**, **SMS**, and **mobile data**. For a real child phone, allow calls/SMS if this is their active phone line.
5. Switch to the child profile and open **Settings → Security & privacy → Device unlock**.
6. Set the child's PIN (add a fingerprint if you like).

> **Reboot note:** After every reboot, GrapheneOS requires the **Owner** profile to be unlocked first before the child profile is usable. Test this before relying on the phone at school or away from home.

---

## 4. Allow app installs temporarily

You will install apps first and lock things down afterward. In the **child profile**:

1. Open **Settings → Apps → Special app access → Install unknown apps**.
2. Allow **Vanadium** to install apps (temporarily).

## 5. Install F-Droid in the child profile

1. Switch to the child profile and open **Vanadium**.
2. Go to the official F-Droid website and download the F-Droid APK.
3. Open the downloaded APK, allow Vanadium to install unknown apps if prompted, and install F-Droid.
4. Open F-Droid and let the repositories update fully.
5. Go back to **Settings → Apps → Special app access → Install unknown apps** and turn **off** unknown app installs for Vanadium.
6. F-Droid needs permission to install apps while you install TimeLimit.io in the next section. You'll turn that off during lockdown (Section 11).

## 6. Install TimeLimit.io

1. In F-Droid, search for **TimeLimit.io** and install it.
2. **Do not configure it fully yet.**

## 7. Install sandboxed Google Play in the child profile (optional)

> **Not using Ever Accountable?** You can skip Sections 7 and 9, and ignore the Ever Accountable checks in later sections. Everything else in this guide still works.

Ever Accountable is installed through the Play Store, so the child profile needs Google Play.

1. In the child profile, open the **GrapheneOS Apps** app.
2. Install **Google Services Framework**, **Google Play services**, and **Google Play Store**.
3. Open **Settings → Apps** and confirm all three are installed in the child profile.
4. Give Play Store and Play services only the permissions they need.
5. Open the Play Store and sign in with the Google account you intend to use for app installation.

Recommended:

- Use a dedicated child/app-install Google account, not your personal Google account.
- Don't grant broad permissions unless needed.
- Keep Google Play contained to the child profile unless another profile needs it.

---

## 8. Set up NextDNS as Private DNS

### Create the NextDNS profile (on a parent computer or phone)

1. Create or log into your NextDNS account.
2. Create a profile for the child phone.
3. Turn on blocking categories:
   - Adult content
   - Pornography
   - Gambling
   - Proxies and VPNs
   - Malware
   - Phishing
   - Newly registered domains (if desired)
   - Social media (if desired)
4. Turn on **logs** and leave them on — you'll review them in the weekly parent check (Section 15).
5. Copy the Android **Private DNS hostname** from NextDNS. It looks like `xxxxxx.dns.nextdns.io` — use your own, not this example.

### Enter it on the phone

In the **Owner** profile:

1. Open **Settings → Network & internet → Private DNS**.
2. Select **Private DNS provider hostname**.
3. Enter your NextDNS hostname and tap **Save**.

### Test it

1. Open Vanadium and visit the NextDNS test page or dashboard.
2. Confirm the phone is using the correct NextDNS profile.
3. Try a site in a blocked category and confirm it's blocked.
4. Confirm the block shows up in the NextDNS logs.

The child profile should not be able to change the Private DNS setting.

---

## 9. Install and configure Ever Accountable (optional, paid)

Ever Accountable is a paid monthly subscription. Skip this section if you only want the free core setup.

Do this **before** the final Settings lockdown.

### Install

1. In the child profile, open the Play Store and install **Ever Accountable**.
2. Open it and sign in (or create the child device under your account).
3. Add the accountability partner/report recipient.
4. Give the device a clear name, such as "Child Pixel" or "Kid GrapheneOS".

### Enable permissions

Ever Accountable walks you through several permissions. Enable:

- **Accessibility** — Settings opens; find Ever Accountable and turn it on.
- **Usage Access** — Settings opens; find Ever Accountable and allow usage access.
- **Device Administrator** — enable Ever Accountable as a device admin if prompted.
- **Notifications** — allow.
- **Screenshots / screen capture** — allow screenshot monitoring if prompted.
- **Battery/background** — set to *unrestricted* battery usage if Android is killing the app.

### Test it with Vanadium

1. Open Vanadium and search harmless test phrases.
2. Leave a page visible for 30–60 seconds.
3. Switch between Vanadium and another app.
4. Check the Ever Accountable dashboard and confirm Vanadium appears, screenshots appear, activity appears, and no permissions are missing.

### Test tamper reporting (setup time only)

1. Temporarily turn off Ever Accountable's Accessibility permission.
2. Check whether the dashboard/report shows a protection gap.
3. Turn Accessibility back on.

---

## 10. Set up TimeLimit.io

TimeLimit.io is the main app-limit and lockdown layer. Blocking the Settings app with TimeLimit works well on this setup.

> **Author's note:** I eventually built my own app (TaskLock) to replace TimeLimit.io after running into a few quirks I didn't love. It's not published yet, so this guide uses TimeLimit.io — if you'd be interested in TaskLock, email diykidphone@proton.me.

### Initial setup

1. Open TimeLimit.io in the child profile and choose the appropriate mode.
2. Set the parent/admin password. **Do not give it to the child.**
3. Add the device/user as the child device if prompted.
4. Confirm TimeLimit sees the installed apps.

### Enable permissions when prompted

- **Usage Access** — lets TimeLimit detect the current app and count usage.
- **Display over other apps** — lets TimeLimit show blocking screens.
- **Device Administrator** — helps detect/prevent uninstall or tampering.
- **Notification Access** — helps block notifications from blocked apps and background playback.
- **Accessibility** — helps TimeLimit force the lock/block screen in some cases.
- **Battery/background** — set to *unrestricted* if blocking is unreliable.

### Create app categories

Set up the categories and put apps in them now, but **don't block Settings or the app stores yet** — you still need them for the remaining setup. Blocking happens in Section 11.

| Category | What goes in it |
|---|---|
| **Always allowed** | Phone, Messages, Contacts, emergency/safety apps, and any other apps you've approved |
| **Limited** | Vanadium, games, media apps |
| **Blocked/Admin** | Settings, F-Droid, Play Store, GrapheneOS Apps, Package installer, any unapproved browser, VPN/proxy apps, app stores, Files (block or limit) |

### Suggested starting limits

- Vanadium, media apps, games: limited daily time
- Settings, app stores, F-Droid, Play Store: will be blocked in Section 11 (parent override only)
- Files: blocked or limited

### Bedtime / downtime

1. Create a bedtime schedule.
2. Block entertainment and browsing during bedtime.
3. Keep Phone/Messages available if needed.
4. Test that emergency communication still works.

### Confirm parent override works

Make sure you can: open TimeLimit.io, enter the parent password, add bonus time, and disable or change a rule. (You'll confirm that you can temporarily allow Settings and the stores once they're blocked in Section 11.)

> **Do not continue until parent override works reliably.**

---

## 11. Lock down the child profile

Do this **only after all apps are installed and tested.** Blocking the Settings app with TimeLimit works well on this setup, so do the steps that need Settings **before** you block it.

### Turn off unknown app installs

1. In the child profile, open **Settings → Apps → Special app access → Install unknown apps**.
2. Turn off unknown installs for Vanadium, F-Droid, Files (and any other file manager), messaging apps, and email apps.

### Restrict files and downloads

If you're worried about APKs or unmonitored files: block or limit Files in TimeLimit.io, block browser downloads if practical, and keep only needed document access.

### Block app stores (don't uninstall them)

- In TimeLimit.io, put **F-Droid, Play Store, GrapheneOS Apps, and any APK installer** in the Blocked/Admin category.
- **Keep F-Droid and the Play Store installed.** Leaving them blocked (rather than uninstalling) means you can easily add new apps later (Section 15).

### Block Settings

1. In TimeLimit.io, put **Settings** in the Blocked/Admin category and require the parent password for access.
2. Try to open Settings from the child profile and confirm TimeLimit blocks it.

### Confirm parent override works with the blocks in place

Using the TimeLimit parent password, confirm you can temporarily allow **Settings** and temporarily allow **Play Store / F-Droid**, then re-block them.

### Confirm the protections hold (supervised)

- **NextDNS:** try to reach Private DNS settings from the child profile; confirm Settings is blocked, NextDNS logs show activity, and DNS is still active.
- **Ever Accountable:** try to open Accessibility settings, remove Device Admin, and uninstall the app. Confirm it's prevented or reported.
- **TimeLimit.io:** try to disable Usage Access, the overlay permission, Accessibility, and Device Admin, and try to uninstall it. Confirm it's blocked or reported.

---

## 12. Disable app installs and updates for the child profile

1. In the Owner profile, open **Settings → System → Users → [Child profile] → App installs and updates**.
2. Select **Disabled**.

The child profile can no longer install or update apps. You'll temporarily switch this back on from Owner whenever you add or update apps (Section 15).

---

## 13. Pre-handoff test checklist

### Normal operation

Test phone calls, SMS/MMS, Wi-Fi, cellular data, Ever Accountable screenshots, TimeLimit blocking, and NextDNS filtering.

### Reboot test

1. Reboot the phone and unlock Owner.
2. Switch to the child profile.
3. Confirm TimeLimit, Ever Accountable, and NextDNS all work and apps open normally.

### Settings tamper test

From the child profile, try each of these:

- Open Settings
- Change Private DNS
- Disable Accessibility, Usage Access, or Device Admin
- Uninstall Ever Accountable or TimeLimit
- Install an APK or a new browser
- Change the date/time
- Create another user/profile

**Expected result:** blocked by TimeLimit, reported by Ever Accountable, or impossible from the child profile.

### Safe Mode test (when you're ready)

Boot into Safe Mode. The admin/parent account should be the only account available and it should be locked.

### Cellular test (after SIM/eSIM activation)

1. Turn Wi-Fi off and confirm cellular data works.
2. Confirm NextDNS still works over cellular.
3. Confirm Ever Accountable reports over cellular.
4. Confirm TimeLimit still blocks correctly.

---

## 14. Final state

**Owner profile:** parent PIN only; minimal apps; used for recovery/admin; never used by the child.

**Child profile:**

- Ever Accountable active and screenshots verified *(if you chose to use it)*
- TimeLimit.io active with time limits configured
- NextDNS Private DNS active
- Settings blocked
- App stores (F-Droid, Play Store) blocked but still installed
- App installs and updates disabled for the child profile
- Unknown app installs disabled
- Only approved apps installed

---

## 15. Maintenance routine

### Weekly

- Check Ever Accountable reports.
- Check NextDNS logs (keep logging enabled).
- Check TimeLimit usage.
- Review installed apps.
- Update apps from F-Droid and the Play Store if needed (use the same unlock/relock steps as *When adding a new app* below).

### Monthly

- Reboot and retest protections.
- Check for GrapheneOS system updates.
- Review app permissions, TimeLimit categories, and NextDNS block lists.
- Confirm the child can't reach Settings or the app stores.

### When adding a new app

1. Switch to the **Owner** profile and go to **Settings → System → Users → [Child profile] → App installs and updates**. Set it to **Enabled** (temporarily).
2. Switch to the **child profile**, open TimeLimit.io, and use the parent password to temporarily allow **Settings** and the store you need (**Play Store** or **F-Droid**).
3. Install the app and configure its permissions.
4. Add it to a TimeLimit category.
5. Check that Ever Accountable can see it and test how NextDNS handles it.
6. Re-block the store and Settings in TimeLimit.io.
7. Switch back to the **Owner** profile and set the child profile's **App installs and updates** back to **Disabled**.
8. From the child profile, confirm the store and Settings are blocked again.

---

*DIYKidPhone is an independent, unofficial guide and is not affiliated with or endorsed by GrapheneOS, Google, Ever Accountable, TimeLimit.io, or NextDNS. Menus and features change; use your own judgment and test everything before handing the phone over. This guide is licensed under CC BY-SA 4.0 — share and adapt it with credit. Latest version: https://diykidphone.github.io*

*This guide is 100% free. Optional tips on Ko-fi help keep it updated: https://ko-fi.com/diykidphone*
