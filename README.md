# Belge Secure Library

<img src="docs/images/library-logo.png" width="88" alt="Belge Secure Library">

**Library server setup** · [Windows and Linux deployment guide](docs/INSTALLATION.md) · [Download Alpha 1 for Windows and Linux x64](https://github.com/OnayGencturk/belge-secure-library/releases/tag/v0.1.0-alpha.1).

**Protect your team's documents. Keep your data on a server you control.**

Bring personal workspaces, shared libraries and project sub-libraries together, with access for the right people and Bsecure-encrypted storage. Connect from Belge Secure Office or use the Library browser interface. Keep the server and storage where your organisation needs them.

> **Development preview — not a finished product.** This software is still being designed and developed. It may contain defects or security vulnerabilities and may lose data or produce incorrect results. It is provided as is, without warranties or legal assurance to the extent permitted by law. Assess suitability, keep independent backups and verify important results. Read the [licence and development-stage terms](LICENSE) before accepting them or exercising the licensed permissions. Mandatory legal rights remain protected.

![Personal and shared areas in Belge Secure Library](docs/images/library-light.jpg)

<details>
<summary>Library in the dark appearance</summary>

![Personal and shared areas in the dark appearance](docs/images/library-dark.jpg)

</details>

## Library guides

- [Installation Handbook](docs/INSTALLATION-HANDBOOK.md) covers Windows and Linux server setup, the first Office connection and backup verification.
- [User Guide](docs/USER-GUIDE.md) covers day-to-day access, working from another computer, and Notes and PDF AutoSave during a connection interruption.

Both guides include illustrated instructions in English, Türkçe, Français, Nederlands (BE) and Deutsch.

[Open the illustrated Library guide](docs/STEP-BY-STEP.md) to save from Office, review encrypted revisions, restore a backup, and set up MFA, roles and storage. Available in English, Türkçe, Français, Nederlands (BE) and Deutsch.

## A space for each kind of work

Keep an individual area for personal work, a shared area for the team and sub-libraries for projects or departments. Members see the areas they are permitted to use. Owners, editors and readers have different responsibilities; opening a document does not grant permission to replace it.

Browse or search the current area, open the document you need and keep its stored versions under the configured retention rules. Administrators can apply quotas rather than letting one area consume all available storage.

![Documents protected in a shared Library area](docs/images/library-documents-light.jpg)

<details><summary>Shared documents in the dark appearance</summary>

![Shared Library documents, dark appearance](docs/images/library-documents-dark.jpg)

</details>

## Office stays your editor

Choose **Work in Library** in Office, sign in, select an authorised area and open a supported document. Docs, Sheets, Slides, Notes and PDF remain the tools you use to work on it. Normal Save and supported AutoSave return changes to the Library, with the save status visible in the editor.

Personal local and Business local work remain separate choices. Installing Office does not install a Library server, and running a Library does not remove the ability to work locally.

[Connect Office to a Library](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/LIBRARY.md).

## Encrypted storage belongs to the space

Library uses the same Bsecure engine as Office and Encryptor. Managed encryption keys belong to each space, including personal areas and sub-libraries. Members sign in under their own permissions rather than sharing the space's encryption password.

Authorised managed documents travel to the editor over HTTPS. The server can decrypt managed content for an authorised request; this is encryption at rest, not zero-knowledge hosting or editing directly on encrypted memory. Administrators and the server's operating system remain part of the trust boundary.

Personal Bsecure files can also be retained as protected files without giving their password to the server. They remain distinct from server-managed documents; do not assume encrypted personal content can be previewed or edited through Library without local decryption.

## Local IP or your own domain

Run a Library on a suitable Windows or Linux server. Use an HTTPS address on the local network, including a fixed local IP, or a domain-based deployment. A public domain and public hosting are not required for local use.

The administrator configures certificate trust for clients, identity, the storage location and service permissions. Storage can use an appropriate server disk or administrator-mounted network location. Direct cloud-service API connectors are not included.

## Administration where it belongs

The browser opens on libraries and areas. Authorised administrators have separate controls for users, permissions, quotas, connection policy, storage, backups, activity and recovery. Server status remains in administration rather than taking over the document workspace.

Choose an MFA policy suited to the deployment: every sign-in, once a day, trusted-device sign-in or password-only access. Trusted-device access remains subject to policy and revocation. TOTP can work offline once a suitable authenticator is available.

An optional IP allowlist can restrict connecting clients to selected IPs or ranges. Review the administrator-access safeguards when applying it. The network policy complements authentication and document permissions; it does not replace them.

[Set up sign-in policy, space roles and a separate encrypted document store](docs/USER-GUIDE.md#set-up-access-and-encrypted-storage).

## Keep an operating plan with the documents

Configure encrypted backups, retention and cleanup from administration. Preview the affected content before an applicable maintenance action, follow its status and keep recovery material separate from the server. A repository backup alone is not a replacement for the keys, identity information and configuration needed to recover the full service.

Signed-update review and rollback are available through the configured maintenance workflow. Access errors, service problems and security events have a place in the administration and follow-up views. These controls require a correctly configured deployment and continuing operator attention.

## Security and privacy by design

Belge Secure Library is being developed with NIS2 cybersecurity objectives and GDPR data-protection principles in mind. Bsecure-encrypted storage, access controls, configurable authentication, security events, retention and recovery controls help organisations build their own data-protection processes around documents.

Self-hosting lets you choose where the service and documents are stored. Compliance also depends on your deployment, access policies, retention decisions and organisational procedures. The software alone does not establish legal compliance or certification.

With an organisation-hosted Keycloak deployment, user accounts and authentication stay with the organisation’s identity service. Office signs in through the browser with OpenID Connect and PKCE. Library keeps memberships, roles and document metadata in its local catalogue under server permissions. With a separate disk or administrator-mounted network store, document objects are Bsecure-encrypted and the local catalogue and service keys stay on the Library server. Changes to a space’s storage target apply to new saves. Existing versions stay in their original locations.

[How protection works across the Belge Secure family](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/SECURITY-AND-PRIVACY.md).

## Before you deploy

[Windows and Linux server deployment guide](docs/INSTALLATION.md) · English, Türkçe, Français, Nederlands (BE), Deutsch.

The guide covers server preparation, trusted HTTPS, Keycloak, MFA, encrypted storage, the first Office connection and recovery planning. The [Alpha 1 release](https://github.com/OnayGencturk/belge-secure-library/releases/tag/v0.1.0-alpha.1) provides Windows and Linux x64 archives and SHA-256 checksums.

Library is a separate server product in development. The current Office and Encryptor beta installers do not include a Library server installer. Deployment requires an administrator, supported storage permissions, HTTPS trust, identity configuration, protected keys and an independent backup/recovery plan.

This workflow does not currently include live simultaneous co-editing. Revision conflicts must be reviewed rather than silently overwriting another user's document. No NIS2/CRA certification, independent security-audit result or unhackability guarantee is claimed.

[Office](https://github.com/OnayGencturk/belge-secure-office) · [Encryptor](https://github.com/OnayGencturk/belge-secure-encryptor) · [Library guide](docs/USER-GUIDE.md)

## Use and support

Free for personal, professional and internal business use. Covered original code may be inspected, modified and redistributed only under the licence: attribution and the free distribution chain must be preserved. Selling it, charging for access or incorporating covered code into a paid product or service is prohibited. See [LICENSE](LICENSE), the [English copy](licenses/LICENSE.en.txt) and the [governing Turkish text](licenses/LICENSE.tr.txt). Third-party components retain their own licence terms.

If this is the kind of software you want to see grow, you can buy me a coffee. Support is voluntary and never a condition of using the software.

[Buy me a coffee](https://buymeacoffee.com/onaygencturk)
