# Microsoft Entra ID (IdP) + Okta (SP): SAML 2.0 SSO integration

A lab build federating Okta to Microsoft Entra ID over SAML 2.0, so Okta stops holding its own passwords and accepts Entra ID's authentication instead.

Built, broken, and fixed in a live Entra ID P2 tenant and an Okta trial org. The three JIT provisioning failures in [Part 5](#part-5-what-actually-broke) are the real ones from this build, with the Okta System Log events that surfaced them.

## Contents

- [Why federate Okta to Entra ID](#why-federate-okta-to-entra-id)
- [How the SAML flow works](#how-the-saml-flow-works)
- [Before you start](#before-you-start)
- [Part 1: Entra ID side (steps 1 to 4)](#part-1-entra-id-side)
- [Part 2: Okta side (steps 5 and 6)](#part-2-okta-side)
- [Part 3: Close the loop (steps 7 and 8)](#part-3-close-the-loop)
- [Part 4: Test it (steps 9 and 10)](#part-4-test-it)
- [Part 5: What actually broke](#part-5-what-actually-broke)
- [Values reference sheet](#values-reference-sheet)
- [Troubleshooting reference](#troubleshooting-reference)
- [What I would do differently in production](#what-i-would-do-differently-in-production)
- [Glossary](#glossary)
- [Resources](#resources)

## Why federate Okta to Entra ID

Every application with its own credential store is a separate attack surface, a separate password policy, and a separate place stale access can hide. In an organisation running Microsoft 365 as its primary productivity platform, defaulting to a separate local login for every third-party SaaS tool (Okta included) multiplies the number of places a compromised or orphaned credential can sit undetected, and multiplies the number of places MFA and Conditional Access have to be independently enforced and independently audited.

| Without a central IdP | With Entra ID as the IdP |
|---|---|
| Separate password per application, so a separate password policy to enforce and audit per app | One credential, one password policy, enforced once |
| MFA configured (or missed) independently per application | One MFA requirement, enforced by Conditional Access, applied to every federated app |
| Offboarding means disabling N accounts across N applications | Disabling one Entra ID account ends the session everywhere it is federated |
| No single place to review what a user can reach | Entra ID's Enterprise Applications view is the single audit point |

Federating Okta to Entra ID means Okta-hosted applications inherit whatever Conditional Access controls (MFA, phishing-resistant authentication, location-based access) already apply to the Microsoft 365 tenant, rather than running a second authentication surface in Okta that someone has to remember to keep in step.

The two roles in this build:

| Role | Platform | What it does |
|---|---|---|
| Identity Provider (IdP) | Microsoft Entra ID | Authenticates the user and issues a signed SAML assertion |
| Service Provider (SP) | Okta | Validates the assertion and grants access |

## How the SAML flow works

```
User attempts to access Okta
          |
          v
Okta redirects the user to Entra ID (SAML AuthnRequest)
          |
          v
User authenticates with Entra ID (+ MFA if a CA policy requires it)
          |
          v
Entra ID issues a signed SAML assertion carrying UPN, email, first name, last name
          |
          v
Assertion is POSTed to Okta's Assertion Consumer Service (ACS) URL
          |
          v
Okta validates the signature against the Entra ID certificate
          |
          +-- User matched in Okta  -> account linked -> access granted
          |
          +-- No match              -> JIT creates the user -> access granted
```

### The one thing that makes this configuration awkward

Entra ID will not save a SAML configuration without an Entity ID and a Reply URL. Those two values come from Okta. But Okta will not generate them until you have created the IdP, and creating the IdP needs the certificate and URLs from Entra ID.

So you cannot do this in a single pass. The order below works around it: enter placeholders in Entra ID (Step 2), build the Okta side, then come back and replace the placeholders with Okta's real values (Step 7). Expect the round trip rather than being surprised by it.

## Before you start

- A Microsoft Entra ID tenant, with Global Administrator or Application Administrator
- An Okta tenant, with Super Administrator or Org Administrator
- An Entra ID P1 or P2 licence, which enterprise application SSO requires
- One test user in both directories, with a matching username or email address
- A scratch text file for the URLs and certificate details you collect along the way

---

## Part 1: Entra ID side

Steps 1 to 4 set up the IdP and produce the three URLs and the certificate that Okta needs.

### Step 1. Create the enterprise application

An enterprise application in Entra ID represents an external service you are integrating for SSO, provisioning, or both. Here it represents Okta.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as Global Administrator or Application Administrator.
2. Go to **Applications** > **Enterprise applications**.
3. Click **+ New application**.
4. Click **+ Create your own application** at the top of the gallery page.
5. In the panel:
   - Name it something that says what it is, for example `Okta-SAML-SSO`. In a tenant with a dozen integrations, the next administrator should not have to open the app to find out what it federates.
   - Select **Integrate any other application you don't find in the gallery (Non-gallery)**.
6. Click **Create**.

The gallery holds pre-built templates for hundreds of SaaS apps. Non-gallery is the right choice here because this is a custom identity federation, and it gives you full control of the SAML configuration rather than a fixed template.

![Enterprise application created in Entra ID](_screenshots/01-entra-app-created.png)

### Step 2. Enter placeholder SAML settings

This is the placeholder pass described above. You are filling the required fields with throwaway values so Entra ID will save the configuration and mint the signing certificate.

1. From the application's **Overview** page, click **Single sign-on** under **Manage**.
2. Select **SAML**.
3. Click **Edit** on **Basic SAML Configuration**.
4. Fill in:

   | Field | What to enter now |
   |---|---|
   | Identifier (Entity ID), required | A placeholder such as `https://www.okta.com/saml2/service-provider/placeholder`. Replaced in Step 7. |
   | Reply URL (ACS URL), required | A placeholder such as `https://yourorg.okta.com/sso/saml2/placeholder`. Replaced in Step 7. |
   | Sign-on URL, optional | Where users land for SP-initiated SSO. Leave blank for now. |

5. Click **Save**.

![Basic SAML configuration with placeholder values](_screenshots/02-entra-basic-saml-config.png)

### Step 3. Check the attribute claims

The assertion carries the user attributes that tell Okta who is signing in. Okta uses them to match an existing account or to build a new one.

1. Click **Edit** on **Attributes & Claims**.
2. Check the defaults:

   | Claim | Source attribute | What it is for |
   |---|---|---|
   | Unique User Identifier (Name ID) | `user.userprincipalname` | The identifier Okta matches or creates the user on |
   | `emailaddress` | `user.mail` | Email address |
   | `givenname` | `user.givenname` | First name |
   | `surname` | `user.surname` | Last name |
   | `name` | `user.userprincipalname` | Display name |

3. Confirm Name ID is `user.userprincipalname`.
4. Add any extra attributes Okta needs with **+ Add new claim**.
5. Click **Save** if you changed anything.

Get the Name ID format wrong and Okta either links the wrong account or creates a duplicate, and it will do so quietly. Both failure modes showed up later in this build, in [Issue 1](#issue-1-firstname-and-lastname-fail-validation) and [Issue 3](#issue-3-email-arrives-null).

![Attributes and claims in Entra ID](_screenshots/03-entra-attributes-claims.png)

### Step 4. Download the certificate and copy the three URLs

Entra ID signs every assertion with an X.509 certificate. Okta needs the public key to verify the signature is genuinely from your tenant.

1. Find the **SAML Certificates** section.
2. Note the status, the expiration date, and the thumbprint.
3. Under **Certificate (Base64)**, click **Download** and keep the `.cer` file. It goes to Okta in Step 6.
4. Click **Edit** on the certificate section and set a **Notification email**. Use a group mailbox, not a person: the renewal reminder has to survive someone leaving.
5. Copy these three values into your scratch file:

   | Value in Entra ID | Where it goes in Okta (Step 6) |
   |---|---|
   | Login URL | Single Sign-On URL |
   | Microsoft Entra Identifier | Issuer URI |
   | Logout URL | Single Logout URL |

An expired SAML certificate breaks every authentication at once, with no warning to users beforehand. Set a calendar reminder 60 days ahead of the expiry date you just noted.

![SAML certificate and the three Entra ID URLs](_screenshots/04-entra-certificate-and-urls.png)

---

## Part 2: Okta side

Steps 5 and 6 tell Okta to trust the Entra ID tenant you just configured.

### Step 5. Add Entra ID as an identity provider

1. Sign in to the Okta Admin Console at `https://yourorg-admin.okta.com`.
2. Go to **Security** > **Identity Providers**.
3. Click **Add Identity Provider**, choose **SAML 2.0 IdP**, click **Next**.
4. Under **General Settings**, name it `Microsoft Entra ID`.
5. Leave **IdP Usage** at the default.
6. Set account matching:

   | Setting | Value | Why |
   |---|---|---|
   | IdP Username | `idpuser.subjectNameId` | Uses the Name ID (the Entra ID UPN) as the incoming identifier |
   | Match against | `Okta username` | Okta searches its directory for a username equal to the incoming Name ID |
   | Account Link Policy | `Automatic` | Links the incoming user to the matching Okta account with no manual step |

7. Under **If no match is found**, select **Create new user (JIT)**. That turns on Just-In-Time provisioning: an unknown user gets an Okta account built from the SAML attributes on first sign-in. Choose **Redirect to Okta sign-in page** instead if you want only pre-provisioned users to get in.
8. Under **Profile Source**, take new user profiles from the IdP, and update existing users' attributes from the assertion.
9. Under **Reactivation Settings**, decide whether a successful Entra ID sign-in should reactivate a deprovisioned user or unsuspend a suspended one. Both are off by default, and in a leaver process you usually want them to stay off.
10. Set a **Default group** if every user arriving through this IdP should land in one Okta group.

![Okta identity provider general settings](_screenshots/05-okta-idp-general-settings.png)

### Step 6. Enter the SAML protocol settings

This is where the values from Step 4 go in.

1. Scroll to **SAML Protocol Settings**.
2. Fill in:

   | Okta field | Value |
   |---|---|
   | IdP Issuer URI | Microsoft Entra Identifier |
   | IdP Single Sign-On URL | Login URL |
   | IdP Signature Certificate | The Base64 `.cer` file from Step 4 |

3. Click **Browse** next to **IdP Signature Certificate**, upload the `.cer`, and confirm Okta accepts it. It should show the expiry, roughly three years out.
4. Leave the security algorithms, binding type, and destination URL at their defaults unless your organisation requires otherwise.
5. Click **Finish** and complete the MFA challenge.
6. Confirm the IdP now appears under **Security** > **Identity Providers**.

![Okta SAML protocol settings](_screenshots/06-okta-saml-protocol.png)

---

## Part 3: Close the loop

Okta has now generated its real ACS URL and Entity ID. Steps 7 and 8 carry them back to Entra ID and wire the attributes into Okta's user profile.

### Step 7. Send Okta's metadata back to Entra ID

This replaces the Step 2 placeholders.

**Option A, upload the metadata file (preferred).** Fewer characters typed by hand means fewer transcription errors.

1. In Okta, go to **Security** > **Identity Providers** and open the Entra ID IdP.
2. Click **Download metadata** to get Okta's SAML metadata XML.
3. In the Entra admin center, go to **Enterprise applications** > your application > **Single sign-on**.
4. Click **Upload metadata file** at the top, upload the XML, and click **Save**.
5. Confirm **Identifier (Entity ID)** and **Reply URL (ACS URL)** now hold Okta's real values.

**Option B, type them in.** From Okta's IdP page, copy the **Assertion Consumer Service URL** and the **Audience URI**, then edit **Basic SAML Configuration** in Entra ID and paste them over the placeholders.

![Entra ID updated with Okta metadata](_screenshots/07-entra-okta-metadata-uploaded.png)

### Step 8. Map the SAML attributes to Okta profile fields

Profile mappings translate assertion attributes into Okta profile fields. Get these wrong and JIT provisioning either fails outright or creates half-populated accounts, which is exactly what happened in Part 5.

1. In Okta, go to **Security** > **Identity Providers** and open the Entra ID IdP.
2. Click **Configure** > **Edit Profile and Mappings**.
3. Set:

   | Okta profile field | Source |
   |---|---|
   | `login` | `appuser.userName` or `idpuser.subjectNameId`, in the Entra ID UPN format |
   | `email` | `appuser.email`, or the email claim from Entra ID |
   | `firstName` | `appuser.firstName`, or the `givenname` claim |
   | `lastName` | `appuser.lastName`, or the `surname` claim |

4. Check each source name character for character against what Entra ID is sending, as configured in Step 3. A name that does not match exactly leaves the field empty and logs nothing useful at the time.
5. Click **Save Mappings**, then **Apply Mappings** to push them to existing users.

![Okta profile attribute mappings](_screenshots/08-okta-profile-mappings.png)

---

## Part 4: Test it

### Step 9. Run the SSO test

1. In the Entra admin center, go to **Enterprise applications** > your application > **Single sign-on**.
2. Click **Test** in the **Test single sign-on** section.
3. Pick a test user and click **Test sign in**.

A working integration sends you to the Entra ID login page, authenticates you, returns you to the Okta dashboard with your name and email populated, and never asks for a second password.

That is not what happened here. The first test returned an Okta `400 Bad Request, GENERAL_NONSUCCESS`, which tells you nothing on its own. The logs in Step 10 are where the actual reasons are, and all three of them are in Part 5.

![Okta 400 error on the first SSO test](_screenshots/09-sso-test-400-error.png)

### Step 10. Read the logs

**Okta System Log.** Go to **Reports** > **System Log** and filter to the test window. Open the authentication attempt and expand it.

Events worth knowing:

| Event | Meaning |
|---|---|
| `user.authentication.sso` | The assertion arrived |
| `user.session.start` | A session was created, so the flow worked |
| `core.user_auth.idp.login_failed` | The IdP login failed |
| `core.user.config.user_creation.failure` | JIT tried to create the user and could not |
| `core.user_auth.idp.saml.unknown_profile_attribute` | A claim arrived that Okta's schema has no slot for |

![Okta System Log](_screenshots/10-okta-system-log.png)

**Entra ID sign-in logs.** Go to **Monitoring & health** > **Sign-in logs**, filter to the test user and window, and open the event. Check **Basic info**, **Authentication Details**, and **Conditional Access**.

This tells you which side owns the problem. A success here with a failure in Okta means authentication was fine and the handoff is at fault. A failure here means the problem never reached SAML.

![Entra ID sign-in log](_screenshots/11-entra-signin-log.png)

---

## Part 5: What actually broke

Three failures, in the order the logs surfaced them. Each one hid the next, so they had to be fixed in sequence.

```
Issue 1: firstName too long, lastName null
        -> Issue 2: unknown schema attribute
                -> Issue 3: email null
                        -> JIT provisioning works
```

### Issue 1: firstName and lastName fail validation

Okta System Log events: `core.user_auth.idp.login_failed`, `core.user.config.user_creation.failure`

```
firstName field failed validation with value
'urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress':
The field is too long.

lastName field failed validation with value 'null':
The field cannot be left blank.
```

**Cause.** The `firstName` mapping pointed at `appuser.subjectNameId`, which returns the Name ID *format* URI rather than a name. The literal string `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress` landed in the field and blew past Okta's length limit.

At the same time `lastName` had no valid mapping to the surname claim, so it arrived null. Okta requires `lastName` to create a user, so the whole JIT attempt failed.

**Fix.**

1. Okta Admin Console > **Security** > **Identity Providers** > the Entra ID IdP > **Edit Profile and Mappings**.
2. Change `firstName` from `appuser.subjectNameId` to `appuser.givenName`, or map it straight to the `givenname` SAML attribute Entra ID sends (`user.givenname` in **Attributes & Claims**).
3. Set `lastName` to `appuser.lastName`, or to the `surname` attribute (`user.surname`).
4. **Save Mappings**, then **Apply Mappings**.
5. Re-run the test and confirm in the System Log that both fields now carry real values.

![System log: firstName and lastName validation failure](_screenshots/12-issue1-field-validation-error.png)

![Corrected firstName and lastName mapping](_screenshots/13-issue1-corrected-mapping.png)

### Issue 2: a claim Okta's schema does not know

Okta System Log event: `core.user_auth.idp.saml.unknown_profile_attribute`

```
AttributeNames: [http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name]
```

**Cause.** Entra ID was sending a `name` claim that Okta's User Schema for this IdP had no target for. Authentication still succeeded, so this one is noise rather than a blocker, but it is noise in the security log and it points at a schema gap.

**Fix, option A: give Okta somewhere to put it.**

1. Okta Admin Console > **Directory** > **Profile Editor**.
2. Open the profile for the Entra ID IdP.
3. **Add Attribute**, with external name `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name`, a readable display name such as `Full Name`, and variable name `fullName`.
4. Save, then map it to an Okta field such as `displayName` if you want the value.

**Fix, option B: stop sending it (what I did).**

1. Entra admin center > **Enterprise applications** > the Okta app > **Single sign-on**.
2. **Edit** on **Attributes & Claims**.
3. Select the `name` claim, delete it, and save.
4. Re-run the test. The `unknown_profile_attribute` event stops appearing.

Option B is the better default when the claim does nothing. Every unnecessary claim grows the assertion and hands the SP user attributes it has no reason to hold, which is data minimisation working against you for no benefit.

![System log: unknown profile attribute](_screenshots/14-issue2-unknown-attribute-error.png)

![Attribute schema updated](_screenshots/15-issue2-resolution.png)

### Issue 3: email arrives null

Okta System Log event: `core.user.config.user_creation.failure`

```
email field failed validation with value 'null':
The field cannot be left blank.
```

**Cause.** The Entra ID `emailaddress` claim was mapped to `user.mail`, and the test user's `mail` attribute was empty. In Entra ID, `mail` is a separate field from the UPN and is not populated automatically, which bites in lab and developer tenants where accounts exist without a licensed mailbox. `email` is required for Okta user creation, so JIT failed again.

**Fix, option A: point the claim at the UPN (what I did).**

1. Entra admin center > **Enterprise applications** > the Okta app > **Single sign-on**.
2. **Edit** on **Attributes & Claims**.
3. Open the `emailaddress` claim and change **Source attribute** from `user.mail` to `user.userprincipalname`.
4. Save.

The UPN is always populated, because it is the login identifier. In a lab tenant it usually looks like `username@tenantname.onmicrosoft.com`.

**Fix, option B: populate `mail`.**

1. Entra admin center > **Users** > the test user > **Edit properties**.
2. Under **Contact information**, fill in **Email**, and save.
3. Re-run the test.

Option A is a lab workaround and should stay in the lab. In production the two values genuinely differ: a UPN of `jsmith@company.onmicrosoft.com` against a mail address of `john.smith@company.com`. Shipping the UPN as the email address there means Okta holds an address that cannot receive mail.

![System log: email field null](_screenshots/16-issue3-email-null-error.png)

![Email claim remapped to user.userprincipalname](_screenshots/17-issue3-resolution.png)

### Result

| Field | Before | After |
|---|---|---|
| `firstName` | Name ID format URI, too long to store | `user.givenname` |
| `lastName` | Null, no valid mapping | `user.surname` |
| `name` claim | Logging `unknown_profile_attribute` | Removed from the assertion |
| `email` | Null, `user.mail` empty on the test account | `user.userprincipalname` |

The assertion now carries a non-null value for every field Okta requires, and JIT builds the user on first sign-in without errors.

![JIT provisioning success in the Okta System Log](_screenshots/18-jit-provisioning-success.png)

![Okta user profile created by JIT](_screenshots/19-jit-user-profile-created.png)

---

## Values reference sheet

Fill the right column in as you work through Parts 1 to 3.

| Value | Where it is used | Your value |
|---|---|---|
| Entra ID Login URL | Okta IdP, Single Sign-On URL | |
| Entra ID Identifier (Entity ID) | Okta IdP, Issuer URI | |
| Entra ID Logout URL | Okta IdP, Single Logout URL | |
| Entra ID certificate file | Okta IdP, IdP Signature Certificate | |
| Okta ACS URL | Entra ID, Reply URL | |
| Okta Entity ID / Audience URI | Entra ID, Identifier | |
| Okta metadata XML | Entra ID, Basic SAML Configuration | |
| Certificate expiry date | Your renewal reminder | |
| Certificate notification email | Entra ID certificate settings | |

## Troubleshooting reference

| Symptom | Where to look | Fix |
|---|---|---|
| Redirects to Entra ID, then authentication fails | Entra ID sign-in logs | Check the user exists in Entra ID, and that no Conditional Access policy is blocking the sign-in |
| Entra ID succeeds, Okta errors | Okta System Log | Check the attribute mappings and Name ID format, and that the ACS URL matches |
| `unknown_profile_attribute` in the Okta log | Okta profile mappings (Step 8) | Add the attribute to Okta's schema, or stop sending the claim ([Issue 2](#issue-2-a-claim-oktas-schema-does-not-know)) |
| Duplicate accounts instead of matches | Name ID format | Entra ID must send the UPN, and Okta must match `Okta username` in the same format |
| Certificate validation errors after some months | Certificate expiry or rotation | Re-download from Entra ID and re-upload to Okta. Keep the old certificate until the new one is verified working |
| Works for some users, not others | User attributes in Entra ID | Check `mail` and UPN are populated on the failing accounts ([Issue 3](#issue-3-email-arrives-null)) |

## What I would do differently in production

1. Upload Okta's metadata XML rather than copying URLs by hand. Step 7 Option A exists because typed URLs are where transcription errors live.
2. Send the certificate notification to a group mailbox. An individual's address stops working the week they leave, which is also the week nobody is watching for the renewal.
3. Put a calendar reminder 60 days before certificate expiry. Expiry breaks every sign-in at once.
4. Check the Okta System Log after the first test, before declaring it working. Issue 2 authenticated successfully and logged a warning the whole time.
5. Leave `email` mapped to `user.mail`, not the UPN. Option A in Issue 3 is a lab workaround and puts an unreachable address in Okta.
6. Decide JIT deliberately. Automatic user creation is convenient and it is also an access path, so if the answer is pre-provisioned users only, set **Redirect to Okta sign-in page**.
7. Leave the reactivation settings off unless you mean them. "Reactivate deprovisioned users" quietly undoes a leaver process.
8. Test with a dedicated test account, not an admin account you need working.
9. Review automatically linked accounts periodically for unintended merges.
10. Grant Application Administrator rather than Global Administrator for managing enterprise application SSO.

## Glossary

| Term | Meaning |
|---|---|
| SAML 2.0 | Security Assertion Markup Language, an XML standard for passing authentication and authorisation data between an IdP and an SP |
| Identity Provider (IdP) | Authenticates the user and issues the assertion. Entra ID here |
| Service Provider (SP) | Relies on the assertion to grant access. Okta here |
| SAML assertion | The signed XML document carrying the user's identity and attributes |
| ACS URL | Assertion Consumer Service URL, the SP endpoint that receives the assertion |
| Entity ID | The unique identifier for an IdP or SP inside the trust relationship |
| Signing certificate | The X.509 certificate whose private key signs assertions. The SP holds the public key to verify them |
| Claims / attributes | The user attributes carried inside the assertion |
| Name ID | The primary identifier in the assertion, used by the SP to identify the user |
| JIT provisioning | Just-In-Time: creating the SP account on first successful authentication when no match exists |
| Account linking | Mapping an incoming IdP identity to an existing SP account |
| Profile mapping | The configuration translating assertion attributes into SP profile fields |
| Federation | The trust relationship letting one system authenticate and another accept the result |
| SP-initiated SSO | User starts at the SP (Okta), which redirects to the IdP |
| IdP-initiated SSO | User starts at the IdP (Entra ID) and is sent to the SP with an assertion |

## Resources

- [Microsoft Entra admin center](https://entra.microsoft.com)
- [Configure SAML-based SSO for enterprise applications](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-saml-single-sign-on)
- [Manage certificates for federated single sign-on](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/manage-certificates-for-federated-single-sign-on)
- [Okta: add a SAML identity provider](https://help.okta.com/en-us/content/topics/security/idp-configure-saml.htm)
- [Okta: profile mappings](https://help.okta.com/en-us/content/topics/users-groups-profiles/usgp-about-profile-mappings.htm)
- [Okta System Log](https://help.okta.com/en-us/content/topics/reports/sys_log.htm)
- [SAML 2.0 technical overview](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html)
