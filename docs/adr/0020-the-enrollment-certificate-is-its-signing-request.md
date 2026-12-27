---
applies-to:
  - "internal/service/certificatesigningrequest/**"
  - "internal/service/enrollmentapprovalpolicy/**"
  - "internal/service/enrollmentrequest/**"
  - "internal/store/certificatesigningrequest/**"
  - "internal/store/enrollmentapprovalpolicy/**"
  - "internal/store/enrollmentrequest/**"
  - "internal/store/model/certificatesigningrequest.go"
  - "internal/store/model/enrollmentapprovalpolicy.go"
  - "internal/store/model/enrollmentrequest.go"
  - "internal/api_server/middleware/enrollment_auth.go"
  - "internal/tasks/enrollment_credential_revocation.go"
source: "EDM-4864 design §4.2"
supersedes: ["0003"]
---

# The enrollment certificate is its signing request, identified by UID

There is no separate resource for enrollment certificates: the existing `CertificateSigningRequest` with the enrollment signer is the certificate's record, so its inventory, issuance, and signing are not duplicated.
It is identified by its UID like every other object, and policies and enrollment requests store that UID next to the name.

## Considered Options

- The name as identity: this was the earlier decision, made to avoid a second identifier. It was dropped because all named kinds now have a UID.
- A separate `EnrollmentCertificate` resource: rejected because it duplicates the signing request and needs a migration of existing certificates.

## Consequences

- A presented certificate is resolved to its signing request only by the digest of its exact bytes, in the organization of the connection. Exactly one must match, otherwise authentication fails and no enrollment request is created. A matching common name or serial number, or a value that the device sends, is not proof.
- The result is stored in `status.enrollmentCertificateName` with the UID. The reference does not prove that the signing request still exists or is not revoked, so code that needs this reads the signing request.
- Enrollment requests without a stored reference stay without one. It is not filled in later and they get no separate classification.
- A certificate without `issuedAt` can still authenticate. It does not satisfy a policy that needs the time of issuance.
- Users still write the name in `spec.certificateName`. Names used by policies or by retained rejections and revocations stay reserved.
