# ACME Repository Review — Baseline Corrections

## 1. Purpose

This note records why the live repository required a documentation refresh and what the refreshed baseline corrects. It is a project-maintenance record, not a substitute for the individual design documents.

## 2. Verified inconsistencies in the live repository at review time

### Root README organizational data

The live root `README.md` still described seven departments and an older workforce distribution. Its company-profile table and organizational table did not match the current company overview. The old root access-control matrix also had an extra department column.

### Physical office layout

The live `Documentation/Physical-Office-Layout.md` still stated that headquarters had two floors. It placed the IT, Red Team, and Blue Team work areas together on Floor 2 and reported 37 workstations on that floor. This conflicted with the current three-floor design and the supplied Floor 2 image, which contains only IT and Blue Team work areas.

### Changelog versus actual file contents

The live changelog stated that documentation had been aligned to the approved six-department, 50-person model. However, the root README and physical-office document still contained older information. The changelog therefore described an intended or partial update rather than the complete state of every file.

### Repository tree versus proposed tree

The live repository root exposed `README.md`, `Documentation/`, and `Web-Applications/`. Some directories described in the README were planned, not yet present in the live tree. Documentation must distinguish existing directories from future structure.

### Floor-plan assets

The two supplied floor-plan images were present in the conversation and included in the refreshed local documentation package. Their presence in this package does not prove that they have been committed to GitHub. The remote `Network/` directory and its image assets must be checked after upload.

## 3. Approved source of truth

- Six departments: Management, IT & Infrastructure, HR, Finance, Red Team, Blue Team / SOC.
- 50 employees: 4, 9, 5, 4, 12, and 16 respectively.
- Three floors: Floor 1 = 13, Floor 2 = 25, Floor 3 = 12.
- Floor 1: Management, HR, Finance, reception, meeting room, employee common area.
- Floor 2: IT & Infrastructure, Blue Team / SOC, server room, network room.
- Floor 3: Red Team office, isolated Research Lab, briefing room, restricted Evidence Store.
- Client relationships and engagement coordination belong to Management.
- VLAN IDs, IP ranges, device models, and firewall rules remain undecided until networking study and Packet Tracer validation.

## 4. Corrections made in this refreshed baseline

- Rewrote the root README using the approved six-department and three-floor model.
- Rewrote the physical-office description to match both supplied plans and the Floor 3 specification.
- Added Floor 3 Research Lab, briefing room, and Evidence Store requirements.
- Mapped physical floors to logical network requirements without treating physical rooms as network segments.
- Added evidence-store access, integrity, and chain-of-custody requirements across access control, policies, database, and incident response documents.
- Aligned requirements, applications, identity, network, and roadmap documentation.
- Added repository navigation and explicit implementation-status language.

## 5. Remaining tasks after upload

1. Replace the stale live files with this baseline.
2. Upload the supplied Floor 1 and Floor 2 images.
3. Create and review the Floor 3 background image.
4. Verify the remote repository tree and all relative links after commit.
5. Update the changelog only after the replacement files are committed.

## 6. Status terminology

- **Planned:** documented but not implemented.
- **In progress:** currently being built or studied.
- **Implemented:** present in the lab.
- **Tested:** validation evidence exists.
- **Complete:** implementation, testing, and documentation are all present.
