# IAM SSO & Lifecycle Lab
 
A hands-on identity and access management lab built on **Okta (Integrator Free Plan)**. It covers single sign-on over OIDC and SAML, MFA and authentication policy, group-based access control, and automated joiner/mover/leaver provisioning.
 
> All users, groups, and data in this lab are fictional. Org URLs, the custom domain, client IDs, and tokens are redacted.
 
## Contents
 
- [Goals](#goals)
- [Progress](#progress)
- [Architecture](#architecture)
- [Directory Design](#directory-design)
- [Key Concepts Demonstrated](#key-concepts-demonstrated)
- [Phase 1 – Tenant and Directory Setup](#phase-1--tenant-and-directory-setup)
- [Phase 2 – OIDC Integration](#phase-2--oidc-integration)
- [Phase 3 – SAML Integration](#phase-3--saml-integration)
- [Phase 4 – Group-Based Authentication Policies](#phase-4--group-based-authentication-policies)
- [Troubleshooting Log](#troubleshooting-log)
- [Production Considerations](#production-considerations)
- [Cleanup](#cleanup)
## Goals
 
- Stand up an identity provider (IdP) with a structured directory
- Integrate applications using **OIDC** and **SAML**
- Enforce **MFA with phishing-resistant possession factors** and group-based access policies
- Automate the **identity lifecycle** (joiner / mover / leaver)
- Document design decisions and troubleshooting like a production rollout
## Progress
 
| Phase | Status |
|---|---|
| Tenant, custom domain, and directory | ✅ Complete |
| OIDC integration (OIDC Debugger) | ✅ Complete |
| SAML integration (SAML Test Lab) | ✅ Complete |
| Group-based authentication policies (stricter MFA for IT_Admins) | ✅ Complete |
| Joiner / mover / leaver automation (SCIM / API) | ⬜ Planned |
 
## Architecture
 
```
 ┌──────────────┐   1. sign-in request     ┌──────────────────────┐
 │   User       │ ─────────────────────▶   │  Okta (IdP)          │
 │ (Kenny, Eng) │                          │  ─ Directory/Groups  │
 └──────────────┘ ◀── 3. ID token ──────── │  ─ Auth policies     │
        │                                  │  ─ Auth server       │
        │ 4. token presented               └──────────────────────┘
        ▼                                            ▲
 ┌──────────────┐        2. MFA (FastPass / passkey) │
 │ App (SP)     │ ───────────────────────────────────┘
 │ OIDC Debugger│
 └──────────────┘
```
 
## Directory Design
 
| Group | Purpose | Members |
|---|---|---|
| Engineering | Access to engineering apps | Alice Chen, Bob Martinez, Kenny Vital |
| Sales | Sales tools only | Carol Smith |
| HR | HR systems; future source of lifecycle events | Evan Brooks |
| IT_Admins | Elevated access; stricter MFA (planned) | Dana Lee |
 
## Key Concepts Demonstrated
 
- **Authentication vs. authorization:** Okta proves *who* Kenny is (password plus a possession factor), then policy decides *what* he can access.
- **Three layers of access control.** A request must pass all three:
  1. **App assignment:** is the user assigned the app (via group)?
  2. **Authentication policy:** how strongly must they authenticate?
  3. **Authorization server access policy:** which clients, grant types, and scopes may receive tokens?
- **Signing in to Okta is not authorization for an app.** Carol (Sales) can sign in to her Okta dashboard, but her OIDC request is denied because she isn't assigned the app.
- **Least privilege:** only Engineering is assigned the app; the redirect URI is a single exact URL with wildcards off; the Device Authorization grant is not enabled; Self Service is disabled.
---
 
## Phase 1 – Tenant and Directory Setup
 
### 1. Custom domain and admin email
 
Okta's Integrator Free Plan requires a **business email address** at signup; personal providers such as Gmail are rejected. To keep the lab separate from any employer, I:
 
1. Registered a custom domain through **Namecheap** (WHOIS privacy on, 2FA enabled on the registrar account).
2. Configured **Namecheap email forwarding**:
   - `admin@<domain>` → personal inbox (Okta admin account)
   - `*@<domain>` catch-all → personal inbox (receives mail for test users)
3. Verified delivery with a test email before signing up.
**Why it matters:** the admin email is the recovery path for the whole tenant. Whoever controls the domain controls the IdP, so the registrar account is protected with MFA.
 
### 2. Okta org
 
- Plan: **Okta Integrator Free Plan** (not the 30-day trial)
- Admin MFA: **Okta Verify** enrolled at first login
### 3. Groups
 
Created under **Directory → Groups**:
 
| Group | Description |
|---|---|
| Engineering | Engineering staff; assigned engineering apps |
| Sales | Sales staff |
| HR | HR staff; future authoritative source for lifecycle |
| IT_Admins | IT administrators; target for stricter policy |
 
![Groups](screenshots/groups.png)
 
### 4. Users
 
Created under **Directory → People → Add person**, activated immediately with an admin-set password:
 
| Name | Username | Group |
|---|---|---|
| Alice Chen | alice.chen@\<domain\> | Engineering |
| Bob Martinez | bob.martinez@\<domain\> | Engineering |
| Kenny Vital | kenny.vital@\<domain\> | Engineering |
| Carol Smith | carol.smith@\<domain\> | Sales |
| Evan Brooks | evan.brooks@\<domain\> | HR |
| Dana Lee | dana.lee@\<domain\> | IT_Admins |
 
![People](screenshots/people.png)


![Engineering members](screenshots/engineering-members.png)
 
### 5. MFA at first sign-in
 
The org's default **authenticator enrollment policy** required each user to enroll a security method on first login. Kenny was prompted to enroll Okta Verify or a passkey before reaching his dashboard, which confirms MFA is enforced from day one.
 
![MFA enrollment](screenshots/mfa-enrollment.png)
 
---
 
## Phase 2 – OIDC Integration
 
**Goal:** sign a user in to an application over OpenID Connect and inspect the ID token Okta issues.
 
The "application" is **OIDC Debugger** (oidcdebugger.com), a tool that acts as a relying party and displays the token it receives.
 
### 1. App integration
 
**Applications → Create App Integration → OIDC – Web Application**
 
| Setting | Value | Reason |
|---|---|---|
| Name | OIDC Debugger Lab | — |
| Client ID | Okta-generated | No legacy system requires a custom ID |
| Client authentication | Client secret | Default for a web app; PKCE not additionally required (see Production Considerations) |
| Grant types | Authorization Code; Implicit (hybrid) with ID token and access token allowed | Implicit used **only** to view the ID token directly in the debugger |
| Client Credentials | Off | Machine-to-machine; no user involved |
| Sign-in redirect URI | `https://oidcdebugger.com/debug` (wildcards off) | Single exact URL; replaced the localhost default |
| Sign-out redirect URI | *(none)* | Not used |
| User consent | Required | Default for the app |
| Assignment | Group: **Engineering** | Group-based access control |
| Self Service | Disabled | Access is admin-granted, not user-requested |
 
![App grant types](screenshots/oidc-app-settings-1.png)
![App redirect URI](screenshots/oidc-app-settings-2.png)
![App assignment](screenshots/app-assignments.png)
 
### 2. Groups claim
 
**Security → API → Authorization Servers → default → Claims**
 
| Name | Include in | Value type | Filter |
|---|---|---|---|
| groups | ID Token, Always | Groups | Matches regex `.*` |
 
![Groups claim](screenshots/groups-claim.png)
 
### 3. Authentication policy

Added a rule **above** the catch-all in the **Any two factors** app sign-in policy:

- **Rule:** Engineering Access (priority 1)
- **Condition:** group = Engineering
- **Access:** two factor types; the possession factor must be phishing-resistant (Okta Verify FastPass or passkey), with user interaction required
- **Re-authentication:** every 1 hour (the catch-all uses 12 hours)

Rules are evaluated top-down and the first match wins. The catch-all also requires two factors with a phishing-resistant possession factor, and additionally excludes phone and email authenticators.

The policy is shared by 4 apps: three Okta system apps (Access Certification Reviews, Workflows, Workflows OAuth) and OIDC Debugger Lab.

![Authentication policy](screenshots/auth-policy-rule.png)
 
### 4. Authorization server access policy
 
**Security → API → Authorization Servers → default → Access Policies**
 
- **Policy:** assigned to the OIDC Debugger Lab client
- **Rule:** grant types Authorization Code + Implicit (hybrid); any user assigned the app; any scopes
![Access policy rule](screenshots/access-policy-rule.png)
 
### 5. Request
 
| Field | Value |
|---|---|
| Authorize URI | `https://<org>.okta.com/oauth2/default/v1/authorize` |
| Scope | `openid profile email` |
| Response type | `id_token` |
| Response mode | `form_post` |
 
### 6. Results
 
#### ✅ Kenny (Engineering): token issued
 
Decoded at jwt.io:
 
| Claim | Meaning |
|---|---|
| `iss` | Issuer: the Okta default authorization server |
| `aud` | Audience: this app's Client ID |
| `sub` | Stable unique user ID |
| `exp` / `iat` | Expiry / issued-at timestamps |
| `email`, `name` | Profile claims from the `email` and `profile` scopes |
| `amr` | `pwd`, `pop`, `mfa`: password plus a possession factor, recorded as MFA |
| `groups` | Group membership: `Engineering` and `Everyone` |
| `nonce` | Ties the token to this request (replay protection) |
 
`Everyone` appears because the claim filter `.*` returns every group the user belongs to. Production would use a narrower filter.
 
![Decoded ID token](screenshots/id-token-decoded.png)
 
#### ❌ Carol (Sales): denied
 
Carol is not assigned the app, so Okta blocked the request with a 400 `access_denied` ("User is not assigned to the client application"). This is the expected negative test. The System Log records it as `app.generic.unauth_app_access_attempt`, outcome FAILURE, severity WARN, target OIDC Debugger Lab.
 
![Carol denied](screenshots/carol-denied.png)
![System Log entry](screenshots/system-log-failure.png)
 
> **Signing in to Okta is not authorization for an app.** Carol authenticates to Okta successfully, but app assignment is checked separately, so the request fails.
 
### 7. Takeaway: three layers of access control
 
```
Request ──▶ [1] App assignment ──▶ [2] Authentication policy ──▶ [3] Auth server access policy ──▶ Token
              (Carol fails here)      (how strong is MFA?)          (which grants/scopes allowed?)
```
 ---

## Phase 3 – SAML Integration

**Goal:** sign a user in to an application over SAML 2.0, inspect the assertion Okta issues, and compare it with the OIDC ID token from Part 2.

The service provider (SP) is **sptest.iamshowcase.com**, a free SAML test site that brands itself "RSA Test Service Provider" and displays the assertion it receives.

### 1. Baseline before the change

Captured before creating the app, so the effect is visible afterward:

- The **Any two factors** app sign-in policy had 4 apps.
- **Engineering** had one assigned app, OIDC Debugger Lab.

![Policy apps before](screenshots/before-auth-policy-apps.png)
![Engineering apps before](screenshots/before-engineering-apps.png)

### 2. SP metadata

SAML trust starts with an exchange of metadata. The SP's metadata file supplied the values Okta needs:

| SP metadata value | Used in Okta as |
|---|---|
| `entityID="IAMShowcase"` | Audience URI (SP Entity ID) |
| ACS (HTTP-POST): `https://sptest.iamshowcase.com/acs` | Single sign-on URL, also Recipient and Destination |
| `WantAssertionsSigned="true"` | Assertion Signature: Signed |
| `AuthnRequestsSigned="false"` | Signed Requests: off |
| NameID formats: `unspecified`, `emailAddress` | Name ID format: EmailAddress |

Okta's IdP metadata was then downloaded as an XML file and uploaded to the SP to complete the exchange.

### 3. App integration

**Applications → Create App Integration → SAML 2.0**

| Setting | Value | Reason |
|---|---|---|
| Name | SAML Test Lab | — |
| Single sign-on URL | `https://sptest.iamshowcase.com/acs` | Copied from SP metadata |
| Audience URI | `IAMShowcase` | Must match the SP Entity ID exactly |
| Name ID format / username | EmailAddress / Okta email | SP supports it |
| Response and assertion signature | Signed (RSA-SHA256, SHA256) | SP requires signed assertions |
| Assertion encryption | Unencrypted | SP metadata publishes no encryption certificate |
| Single Logout / Signed Requests | Off | SP does not offer them |
| Authentication context class | PasswordProtectedTransport | Okta default |
| Assignment | Group: **Engineering** | Group-based access control |
| Self Service | Disabled | Access is admin-granted |

![SAML app settings](screenshots/saml-app-settings.png)

### 4. Attribute statements

Configured under the app's **Sign On** tab, using the legacy attribute tables:

| Attribute | Value |
|---|---|
| `email` | `user.email` |
| `firstName` | `user.firstName` |
| `lastName` | `user.lastName` |

**Group attribute:** `groups`, filter **Equals** `Engineering`.

![SAML attribute statements](screenshots/saml-attributes.png)
![SAML assignments](screenshots/saml-assignments.png)

### 5. Authentication policy

The app landed on the same **Any two factors** policy as OIDC Debugger Lab, which now has 5 apps. The Engineering Access rule from Part 2 therefore applies here too: two factors with a phishing-resistant possession factor, and re-authentication every hour for Engineering members.

![Policy apps after](screenshots/after-auth-policy-apps.png)
![Engineering apps after](screenshots/after-engineering-apps.png)

### 6. Results

#### ✅ Kenny (Engineering): signed in

Kenny started from the test SP, authenticated at Okta, completed MFA, and was returned to the SP, which displayed his assertion.

| Assertion element | Value |
|---|---|
| NameID | Kenny's email (domain redacted), format `emailAddress` |
| `firstName` / `lastName` | Kenny / Vital |
| `email` | Kenny's email (domain redacted) |
| `groups` | `Engineering` |
| AuthnContextClassRef | `PasswordProtectedTransport` |

![Assertion subject](screenshots/saml-assertion-subject.png)
![Assertion authentication details](screenshots/saml-assertion-authn.png)
![Assertion attributes](screenshots/saml-assertion-attributes.png)

#### ❌ Carol (Sales): denied

Carol is not assigned the app. Okta's sign-in page shows "User is not assigned to this application." The System Log records `app.generic.unauth_app_access_attempt`, outcome FAILURE, severity WARN, target SAML Test Lab. This is the same event type as the OIDC denial in Part 2.

![Carol denied](screenshots/saml-carol-denied.png)
![System Log entry](screenshots/saml-system-log-failure.png)

### 7. OIDC vs SAML in this lab

| | OIDC (Part 2) | SAML (Part 3) |
|---|---|---|
| Artifact | ID token (signed JWT) | Assertion (signed XML) |
| App identifier | Client ID | Entity ID / Audience (`IAMShowcase`) |
| Return endpoint | Redirect URI | ACS URL |
| Trust setup | Client registered in Okta; redirect URI allow-listed | Metadata exchanged both ways |
| Groups | `groups` claim, filter `.*`: returned `Engineering` and `Everyone` | Group attribute, filter Equals `Engineering`: returned `Engineering` only |
| MFA evidence in the artifact | `amr`: `pwd`, `pop`, `mfa` | AuthnContext: `PasswordProtectedTransport` (no MFA indication) |
| Layers a request must pass | App assignment, authentication policy, authorization server access policy | App assignment, authentication policy |
| Denial for an unassigned user | 400 page: "User is not assigned to the client application" | Okta sign-in page: "User is not assigned to this application" |
| Typical use | Modern web, mobile, and API-backed apps | Enterprise and legacy web apps |

### 8. Takeaways

- **Okta enforced MFA, but the SAML assertion doesn't prove it.** Kenny completed MFA, yet the assertion only states password-protected transport. The OIDC token's `amr` did record it. An SP that must verify MFA can't rely on this assertion alone.
- **A narrow group filter returns less.** The OIDC `.*` filter leaked `Everyone`; the SAML "Equals Engineering" filter sent only the group the app needs.
- **Assignment is checked first in both protocols.** Carol is denied the same way, with the same System Log event.
- **One policy now covers more apps.** Adding the SAML app to the shared policy means a change to the Engineering Access rule affects both apps and three Okta system apps.
- **Matching values matter.** The Audience and ACS URL were copied from the SP metadata, since a mismatch there is the most common SAML failure.
---

## Phase 4 – Group-Based Authentication Policies

**Goal:** require stronger authentication for one group (IT_Admins) than for everyone else, without changing what other users experience.

### 1. Baseline before the change

**Test user:** Dana Lee, the only member of **IT_Admins**.

Captured before building the rule:

- The **Okta Dashboard** has its own app sign-in policy, separate from the **Any two factors** policy used by the OIDC and SAML apps. The Dashboard policy protects 1 app.
- That policy has a single **Catch-all** rule: any 2 factor types, re-authentication every 12 hours, and **Okta Verify - TOTP** accepted as the second factor. The only possession constraint is "Require user interaction".
- Dana's sign-in therefore offered **Enter a code** (a six-digit Okta Verify code), which can be phished.

![App sign-in policies](screenshots/app-signin-policies.png)
![Dashboard policy rules before](screenshots/before-dashboard-policy-rules.png)
![Dana sign-in before](screenshots/before-dana-signin.png)
![IT_Admins group](screenshots/before-it-admins-group.png)
![IT_Admins apps](screenshots/before-it-admins-apps.png)

### 2. Passkey enrollment

A phishing-resistant rule only works if the user has a phishing-resistant factor. Before adding the rule, Dana enrolled a **passkey** (iCloud Keychain) alongside Okta Verify (iPhone), so the rule would not lock her out.

![Passkey setup](screenshots/dana-passkey-setup.png)
![Passkey enrolled](screenshots/dana-passkey-enrolled.png)

Dana then signed out and back in. Her options were Password, Passkey and Okta Verify code, and the passkey sign-in succeeded. This confirmed the passkey worked before the rule existed.

### 3. The rule

Added to the **Okta Dashboard** policy (not the Okta Admin Console policy, which was left untouched).

| Setting | Value |
|---|---|
| Rule name | IT Admins Strict |
| IF | Group membership includes `IT_Admins` |
| THEN | Allowed after successful authentication, **any 2 factor types** |
| Possession factor constraints | **Phishing resistant** and Require user interaction (any interaction) |
| Authentication methods | Allow any method that can be used to meet the requirement |
| Re-authentication | Every **30 minutes** |
| Priority | **1**, above the Catch-all |

![Rule conditions](screenshots/itadmins-rule-conditions.png)
![Rule requirements](screenshots/itadmins-rule-requirements.png)
![Rule re-authentication](screenshots/itadmins-rule-reauth.png)
![Dashboard policy rules after](screenshots/after-dashboard-policy-rules.png)

Rule order matters. Okta evaluates rules from the top and stops at the first match, so a group rule placed below the Catch-all would never apply.

### 4. Results

#### ✅ Dana (IT_Admins): code option removed, passkey works

After the rule, Dana's verification screen offered **Passkey** and **Password** only. The Okta Verify code option was gone. She signed in with her passkey and reached her dashboard.

![Dana sign-in after](screenshots/after-dana-signin.png)

#### ✅ Kenny (Engineering): unchanged

Kenny is not in IT_Admins, so he falls through to the Catch-all. His screen still offers **Enter a code**, Passkey and Password. This shows the rule is scoped to the group and does not affect other users.

![Control sign-in](screenshots/after-control-signin.png)

### 5. Before and after

| | IT Admins Strict | Catch-all (everyone else) |
|---|---|---|
| Applies to | Group `IT_Admins` | Any request |
| Second factor accepted | FastPass or Passkey | TOTP, FastPass or Passkey |
| Phishing resistant required | Yes | No |
| Re-authentication | Every 30 minutes | Every 12 hours |

### 6. Takeaways

- **Group-scoped rules change one population only.** Dana lost the code option; Kenny kept it.
- **Enroll the stronger factor before enforcing it.** Dana had a working passkey first, so the rule could not lock her out.
- **Different apps can sit on different policies.** The Okta Dashboard policy was weaker than the Any two factors policy used by the apps in Parts 2 and 3. Checking which policy actually covers an app matters more than assuming one default applies everywhere.
- **Scope of this rule.** It governs sign-in to the Okta Dashboard. The Okta Admin Console has its own policy, which this lab did not change.
- **Not tested:** the 30-minute re-authentication interval was configured but not observed in the lab. 
## Troubleshooting Log
 
Real issues hit while building this lab: the symptom, the root cause, and the fix.
 
> **Method:** after each failure I checked **Reports → System Log** for the failed event before changing any settings.
 
### 1. Okta signup rejected personal email
 
- **Symptom:** "Business email required" on the Integrator Free Plan signup.
- **Cause:** Okta free orgs only accept corporate-domain email addresses.
- **Fix:** registered a custom domain and set up email forwarding (`admin@<domain>` → personal inbox). Avoided using a work email so the lab stays independent of any employer.
### 2. Engineering group not offered during app assignment
 
<!-- CONFIRM: cause and exact steps for this entry -->
- **Symptom:** the group picker in the app creation wizard did not list the Engineering group.
- **Fix:** skipped assignment in the wizard and assigned the group afterward under **App → Assignments → Groups**.
### 3. Test user forced to set up security methods
 
- **Symptom:** Kenny was prompted to enroll an authenticator on first sign-in.
- **Cause:** expected behavior; the default authenticator enrollment policy requires MFA.
- **Fix:** enrolled an authenticator. MFA was left on deliberately.
### 4. Only FastPass or a passkey accepted as the second factor
 
<!-- CONFIRM: which authenticator you actually used -->
- **Symptom:** the rule summary listed only Okta Verify FastPass and passkey as additional factors.
- **Cause:** the rule's possession-factor constraint is "Phishing resistant, Require user interaction". The password can be the first factor, but only phishing-resistant authenticators satisfy the second. Okta notes that phishing resistance varies by app, browser, and OS.
- **Fix:** completed enrollment with an eligible authenticator. Relaxing the constraint was possible but unnecessary.
### 5. 400 Bad Request at the authorize endpoint
 
<!-- CONFIRM: what was wrong with the first request -->
- **Symptom:** "400 Bad Request – Your request resulted in an error."
- **Cause:** the OIDC request did not match the app configuration.
- **Fix:** used the org's non-admin domain with `/oauth2/default/v1/authorize`, confirmed by loading `/.well-known/openid-configuration`.
- **Note:** this is a different 400 from entry 8. Read the message text and check the System Log to tell them apart.
### 6. "Policy evaluation failed for this request"
 
- **Symptom:** the request got past app sign-on but no token was issued.
- **Cause:** the **default authorization server** had no access policy rule covering this client and the **Implicit** grant type.
- **Fix:** added an access policy assigned to the client, with a rule allowing Authorization Code + Implicit for any user assigned the app.
- **Lesson:** app sign-on policy and authorization server policy are separate layers, and both must allow the request.
### 7. Self Service warning
 
- **Symptom:** "Self Service cannot be enabled for this app because it is not enabled for the org."
- **Cause:** informational; Self Service is off org-wide.
- **Fix:** none needed. Left disabled on purpose, since access is granted by group assignment.
### 8. 400 "User is not assigned to the client application" (Carol)
 
- **Symptom:** after authenticating, Carol got a 400 with `access_denied`.
- **Cause:** Carol (Sales) isn't assigned the app. The System Log shows `app.generic.unauth_app_access_attempt`, FAILURE, severity WARN.
- **Fix:** none; this is the intended negative test.
### 9. `groups` claim missing from the ID token
 
- **Symptom:** the ID token contained no `groups` claim.
- **Cause:** the claim existed but had no filter, so Okta emitted no groups.
- **Fix:** set the filter to **Matches regex `.*`**. Kenny's token then showed `Engineering` and `Everyone`.
- **Lesson:** a groups claim needs a filter. `.*` returns every group, so production should use a narrow filter.
### Quick reference
 
| Error | Layer | Where to look |
|---|---|---|
| 400 "User is not assigned to the client application" | App assignment | App → Assignments; System Log |
| 400 Bad Request (generic) | Request configuration | OIDC Debugger fields vs. app settings |
| Policy evaluation failed | Authorization server | Security → API → Authorization Servers → Access Policies |
| No `groups` claim in token | Claims | Authorization Servers → default → Claims (check the filter) |
 
---
 
## Production Considerations
 
- Use **Authorization Code + PKCE** and disable the implicit grant (implicit, including access-token-via-implicit, was enabled here only to inspect ID tokens easily). Require PKCE on the app.
- Narrow the `groups` claim filter so apps only receive the groups they need, not `Everyone` and every other group.
- Scope access policy rules to specific scopes and groups instead of "any scopes".
- Manage Okta configuration as code (e.g., the Okta Terraform provider) for review and repeatability.
- Separate admin accounts from day-to-day accounts; require phishing-resistant MFA for all admins.
- Forward the Okta System Log to a SIEM for alerting on failed policy evaluations and admin changes.
- Keep a break-glass admin account with documented recovery steps.
- Encrypt SAML assertions when the SP supports it, and use signed authentication requests.
- Rotate the SAML signing certificate before it expires (this lab's certificates expire in 2036) and document the rotation steps.
- Use narrow group attribute filters; send only the groups an app needs.
- If an SP must verify MFA, confirm what the IdP can assert; the authentication context here did not indicate it.
- A free public test SP is fine for a lab, but real SPs should be onboarded through the vendor's SAML documentation or an Okta Integration Network app.
- Enforce phishing-resistant authentication for administrators, and enroll at least two phishing-resistant factors per admin (for example, two passkeys) plus a documented recovery path, so losing one device does not lock an admin out.
- Review every app sign-in policy, including the ones attached to Okta's own apps; do not assume the strongest policy covers everything.
- Keep a break-glass admin account that is excluded from group-scoped rules and is monitored and alarmed.
- Use "Require device passcode or biometric user verification" for admin rules when all admin devices support it.
## Cleanup
 
After the lab: delete the test users, remove the `*@<domain>` catch-all forwarding, and delete the OIDC and SAML apps and any unused policies.

## Tools
 
Okta Integrator Free Plan · OIDC Debugger · sptest.iamshowcase.com (SAML test SP) · jwt.io · Namecheap (custom domain + email forwarding)
