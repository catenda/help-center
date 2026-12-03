# MFA options for an organization

Organizations are set up by Catenda, and their options are changed by Catenda support.

## 1. **Enforce that all users require MFA**

Enterprise customers can request the enforcement of MFA for users participating in their projects. With this option all users are required to have MFA set up to join projects that are owned by your organization. A company with several organizations is best served by enforcing MFA on all of them, because a set of projects is only as secure as its weakest link.

## 2. **Internal SSO users do not require MFA**

This option is set together with **Enforce that all users require MFA**. People who sign in through [single sign-on (SSO)](https://support.catenda.com/en/articles/18706830-single-sign-on-sso) on the organization's own domains then skip Catenda MFA and sign in with the organization's own sign-in procedure. Whether that sign-in requires MFA is set in the organization's own identity provider. Everyone else still uses Catenda MFA in the organization's projects.

## 3. **Require non SSO users to have MFA**

Everyone who signs in with a Catenda password uses Catenda MFA in the organization's projects. Everyone who signs in through SSO skips Catenda MFA and signs in with their own company's sign-in procedure, whether they are from the organization's own domains or from another company. This option fits an organization whose projects include people from other companies who sign in through their own company's SSO, such as consultants or resellers. By choosing it, the organization trusts every company whose people it invites to its projects to have MFA set up correctly in their own identity provider. Whether those companies require MFA, and how, is their own decision.

Read more about [which MFA option fits which situation](https://support.catenda.com/en/articles/18706830-single-sign-on-sso#sso-and-mfa).
