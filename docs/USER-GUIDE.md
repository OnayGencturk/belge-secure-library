# Working with Belge Secure Library

[Open the illustrated Library guide](STEP-BY-STEP.md) for saving, restoring, MFA, roles and separate document storage.

## Choose the server and keep local work available

Library is installed separately on a suitable Windows or Linux server. Office is the client; its Personal local and Business local modes remain available. Ask the server administrator for the HTTPS address, identity configuration and certificate-trust setup.

## Sign in and choose an area

Open the Library browser interface or choose Work in Library in Office. Sign in using the organisation's policy, select the organisation and choose an authorised personal or shared area. Sub-libraries can have separate permissions and managed keys.

## Open, change and save

Open supported documents in the relevant Office editor. Save and supported AutoSave return changes to the Library. Keep an eye on the save status before closing or disconnecting. Reader permission is not editor permission. If a revision conflict appears, preserve the necessary copy and review the conflict.

## Understand managed and personal protection

Managed documents are encrypted at rest using the family's Bsecure engine. The authorised server can decrypt them for an authorised editor over HTTPS. Space keys are managed by the service; they are not shared login passwords. Personal Bsecure files retain their own password-based protection and are handled separately.

## Administration

An authorised administrator manages users, roles, areas, quotas, storage, HTTPS trust, sign-in/MFA policy and the optional IP allowlist. Backups, retention, recovery, signed updates and activity controls belong in administration. Configure the required operating-system identities and protected keys before treating a deployment as ready for real documents.

## Set up access and encrypted storage

1. In Library administration, choose the sign-in policy. Options include TOTP at every sign-in, once daily, trusted-device access and password-only access. Review device trust and revocation under the organisation’s policy. With an organisation-hosted Keycloak deployment, user accounts stay with that identity service.
2. In the shared area, assign the appropriate **Owner**, **Editor** or **Reader** access. Editors can return document changes to the space. Readers can open documents where granted access. Review membership when responsibilities change.
3. Configure the document store for the area. Library can place Bsecure-encrypted document objects on a separate disk or administrator-mounted network storage. The catalog and protected service keys remain on the Library server. The authorised service uses its keys to serve permitted documents over HTTPS.

These controls support access, confidentiality and recoverability objectives under frameworks such as GDPR and NIS2. Include configuration, access review, retention and recovery in the organisation’s own procedures and assess the applicable obligations.

## Recovery and continuing operation

Keep independent recovery material for documents, keys, identity and deployment configuration. Store the backup separately and plan how to restore to an unused destination. Review security/service warnings and failed sign-ins in the available administration views. A backup or successful sign-in alone does not establish compliance or complete security.

Live simultaneous co-editing and direct cloud-storage API connectors are not included. Office and Encryptor installers do not install this server.

[Back to Library](../README.md) · [Office connection guide](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/LIBRARY.md)
