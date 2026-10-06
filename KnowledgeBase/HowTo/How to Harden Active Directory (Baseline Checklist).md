# How to Harden Active Directory (Baseline Checklist)

> [!NOTE]
> **Goal**
> The [[Active Directory]] counterpart to [[How to Harden a Linux Host (Baseline Checklist)]] — Microsoft's own [Best Practices for Securing Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory), reduced to an ordered checklist. AD is the identity system for the whole estate, so its compromise is the organisation's compromise.

## The three attack vectors it is written against

1. **Common entry points** — missing antivirus, missing patches, misconfiguration, and old/unsupported software.
2. **Credential theft** — specifically targeting Enterprise Admins, Domain Admins, Administrators, domain controllers and PKI. See [[Password Spraying and Credential Stuffing]] and [[Windows Privilege Escalation]].
3. **Domain controller compromise** — the end state the other two exist to reach.

## The checklist

1. **Reduce the AD attack surface** — close the gaps that make the above easy; this is the framing step, not a separate task. See [[Attack Surface]].
2. **Avoid granting excessive privileges.** Three built-in groups have the highest privileges by default — **Enterprise Admins, Domain Admins, Administrators**. Protect those three, plus any other group given elevated rights.
3. **Implement a least-privilege administrative model.** Don't use highly privileged accounts for everyday administrative tasks. Admin accounts get the baseline privileges needed for the job and no extras, and the same account should not carry the same privileges across systems unless it genuinely must.
4. **Audit where privileges are actually granted** — check the infrastructure areas where excessive privileges accumulate quietly: nested groups, delegated OU permissions, service accounts. [[BloodHound]] is the practical tool for finding these.
5. **No permanent membership in the high-privilege groups.** Elevate just-in-time instead — see [[Three Pillars of Identity (AM, IGA and PAM)|PAM]].
6. **Use secure administrative hosts.** Dedicated machines with no email, browser or Office; MFA for privileged accounts; physical security on a par with system and network security. Full detail: [[Secure Administrative Hosts (Privileged Access Workstations)]].
7. **Require [[Multi-Factor Authentication (MFA)|MFA]]** whenever privileged accounts are used or administrative tasks are performed.
8. **Protect domain controllers** with Group Policy security baselines and application allow-listing — see [[AppLocker and Group Policy (gpedit.msc)]] and [[Smart App Control and WDAC]].
9. **Monitor AD for signs of attack or compromise.** Use legacy audit categories and subcategories, or preferably **Advanced Audit Policy**, and read the results — see [[Windows Event Log and Event Viewer]] and [[SIEM (Security Information and Event Management)]].
10. **Harden service accounts** — long, rotated passwords and no unnecessary [[SPN (Service Principal Name)|SPNs]], because Kerberoasting targets exactly these.
11. **Plan for compromise.** Assume it will happen and have the response rehearsed in advance; the [[Defence in Depth]] argument about checklists beating improvisation applies here more than anywhere.

## Why "plan for compromise" is the last item and not an afterthought

The lecture's own framing of centralised systems: where are its servers, where are its config files, how is it monitored, what are the default policies, and what is lost if central support is lost? A domain with no answer to the last question has no recovery plan — compare [[NotPetya (2017)]], where an entire AD forest survived only because one domain controller happened to be offline during the outbreak.

## See also

- [[Active Directory]] · [[Active Directory Forests, Trees and OUs]] · [[Read-Only Domain Controller (RODC)]] · [[Kerberos]]
- [[Secure Administrative Hosts (Privileged Access Workstations)]] · [[Three Pillars of Identity (AM, IGA and PAM)]] · [[Multi-Factor Authentication (MFA)]]
- [[Windows Privilege Escalation]] · [[BloodHound]] · [[How to Harden a Linux Host (Baseline Checklist)]]
- Reading: [[Week 08 - Identity and Access Management]]
