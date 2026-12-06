# Engineering tickets · Corporate Website & Membership Platform

[Project reflection](README.md)

**Reading guide:** Merged means a change was integrated into source history; Implemented describes recorded implementation work; Feature branch or Development iteration indicates work whose final integration is not established here; Technical review and Research do not imply implementation. Verified locally, Verified workflow and Deployment checks recorded indicate the specific checks described, not a comprehensive assurance of production behaviour.

**Acceptance vs evidence:** Acceptance criteria are illustrative scenarios unless the evidence section specifically reports a completed check. Example data is fictional; source code, private issue links and internal records are excluded.

**Record type:** Retrospective engineering work log. IDs were assigned for this portfolio; they are not original issue-tracker IDs. The entries cover features, fixes, reviews and research, not a count of independently shipped tickets.

The website served prospective clients and signed-in members. The separate Operations Management Portal handled staff-side assignment.

## Start here — selected engineering decisions

- [MEMBER-02 — Create a member session and protect private pages](#member-02)
- [MEMBER-04 — Check resource ownership before streaming the download](#member-04)
- [MEMBER-05 — Verify that storage and metadata survive a deployment together](#member-05)
- [MEMBER-07 — Estimate bookkeeping fees from workload inputs](#member-07)

---

<a name="member-01"></a>

## MEMBER-01 · Give visitors a public route to service information

**Implemented**

**Problem**

Prospective clients needed to understand the company’s services without encountering the member login barrier.

**My contribution / approach**

I built the public service pages and kept public browsing and authentication entry points in the same Next.js website. This gave the two audiences separate paths through one site.

**Acceptance criteria**

- An anonymous visitor can open public service pages and find the member sign-in entry.
- Public navigation does not require a member session.
- A direct visit to a public service page remains usable across refresh and mobile layout.

**Evidence and scope**

The application snapshot supports the implemented separation of public and member navigation.

<a name="member-02"></a>

## MEMBER-02 · Create a member session and protect private pages

**Implemented · Verified locally**

**Problem**

The same data layer served employee and member workflows. A session issued to one audience should not automatically grant access to the other interface.

**My contribution / approach**

I connected member sign-in and session lookup to the shared PostgreSQL data via Prisma, using an application-specific member session and account role. I made access checks part of private navigation and the independent server request path.

**Acceptance criteria**

- A valid test member can sign in and refresh the member page without losing the expected session.
- A signed-out visit to the dashboard returns to sign-in.
- An account that is only eligible for the staff interface cannot open the member dashboard through a member session.

**Evidence and scope**

The member system notes and HTTP checks cover the separate sessions and anonymous navigation. Role separation is a property of both applications.

<a name="member-03"></a>

## MEMBER-03 · List files assigned to the signed-in member

**Implemented · Verified locally**

**Problem**

After staff assigned material, the member site needed to reflect the shared record and show only the resources intended for that account.

**My contribution / approach**

I integrated the member resource list with shared file metadata. PostgreSQL held ownership and file details, while the file contents remained in private storage. Staff could assign material once and the member view could query it directly.

**Acceptance criteria**

- Assign a synthetic resource to Member A through staff operations. It becomes visible in Member A’s list.
- Member B’s list does not contain that item. Member B’s own items remain visible.
- A member with no assigned resources reaches the intended empty state.

**Evidence and scope**

The member and staff architecture notes confirm the shared metadata and storage boundary. Local isolation checks cover two-member visibility.

<a name="member-04"></a>

## MEMBER-04 · Check resource ownership before streaming the download

**Deployment checks recorded**

**Problem**

Showing only assigned files in the UI could not establish who was entitled to retrieve a resource on a later request.

**My contribution / approach**

I scoped the download query to the requested document, the current member and the eligible resource type, then returned the file from private storage. A generic missing-file response covers resources outside the current member’s scope.

**Acceptance criteria**

- The owning test member receives the intended bytes and a usable download filename.
- A different authenticated member receives the same response class as a missing document.
- A signed-out request is rejected and a resource outside the eligible type is unavailable through this path.

**Evidence and scope**

The member deployment and local HTTP checks recorded the owner, cross-account and anonymous paths.

<a name="member-05"></a>

## MEMBER-05 · Verify that storage and metadata survive a deployment together

**Deployment checks recorded**

**Problem**

A copy of the database alone cannot recreate downloads because the file contents live separately. A working public landing page is also insufficient evidence that member delivery works.

**My contribution / approach**

I carried the file and metadata boundary into deployment verification. The run checked member sign-in, resource visibility and an actual download after the applications and private file storage were moved into place.

**Acceptance criteria**

- A synthetic existing member and resource are available after the approved restore or deployment.
- An actual authenticated file download matches the expected content.
- A deliberately missing storage object is handled as a failed download, with the record discrepancy visible to staff during verification.

**Evidence and scope**

Deployment records confirm working sign-in and download checks. The missing-object scenario is an acceptance replay for this walkthrough.

<a name="member-06"></a>

## MEMBER-06 · Migrate service details into the bilingual site

**Implemented**

**Problem**

Prospective clients needed to reach the same service detail from either site language. English coverage and Chinese content parity required a design that could carry different copy without losing navigation.

**My contribution / approach**

I migrated service pages into the locale-aware routes and completed the English service detail set. I kept navigation, service descriptions, process and pricing sections within the shared service page system, while retaining the information each language needed.

**Acceptance criteria**

- Open a synthetic or approved service in both language routes and verify the service identity stays the same.
- The relevant process and pricing sections are reachable in each language.
- Direct navigation, reload and a return to other services work across both locale routes.

**Evidence and scope**

Authored service migration and English detail commits establish the implementation. No user-conversion result was measured.

<a name="member-07"></a>

## MEMBER-07 · Estimate bookkeeping fees from workload inputs

**Implemented**

**Problem**

A base bookkeeping package does not show how sales, staff, invoice volume and optional work affect a visitor’s likely cost.

**My contribution / approach**

I built the bookkeeping fee calculator with a selectable package, workload increments and additional services. It responds to each input and pairs the total with its contributing selections, so the reader can understand changes before enquiring.

**Acceptance criteria**

- Select a base plan with zero increments and confirm its baseline display.
- Change sales, staff and invoice inputs individually and verify the corresponding amounts change without disturbing unrelated selections.
- Toggle an optional service off and check both the displayed breakdown and total update.

**Evidence and scope**

The authored bookkeeping calculator commit contains the controls and calculation. The case omits commercial rates.

<a name="member-08"></a>

## MEMBER-08 · Estimate corporate-change fees by region and selected items

**Implemented**

**Problem**

Corporate change work could involve several service items and different quoting conditions by region. A single fixed number would hide what the visitor had chosen.

**My contribution / approach**

I implemented region and multi-item selection for corporate changes. The estimator carries optional handling choices and recalculates the breakdown as the region or selected service changes.

**Acceptance criteria**

- Compare one synthetic service selection for two supported regions and verify the selected regional rules drive the result.
- Select multiple items, then remove one. The remaining selections and their amounts persist.
- Toggle the optional handling states and confirm they are shown only when selected.

**Evidence and scope**

The authored corporate changes estimator commit records the implementation. Internal fee schedules stay outside the case.

<a name="member-09"></a>

## MEMBER-09 · Estimate tax services using selected work and optional conditions

**Implemented**

**Problem**

Tax enquiries often combine multiple services with conditional costs. Visitors needed to understand which work and additional conditions an estimate represented.

**My contribution / approach**

I built a tax service calculator with independent selections and flags for applicable additional handling. The breakdown responds to both service selections and optional conditions without assuming every case has the same pricing needs.

**Acceptance criteria**

- Pick two synthetic tax services and verify their contributions are combined correctly.
- Change one conditional option and confirm only the related part of the estimate changes.
- Clear a service and verify the resulting breakdown reflects the remaining items.

**Evidence and scope**

The authored tax estimator change confirms the interface and pricing logic. This case explains the engineering workflow without publishing amounts.

<a name="member-10"></a>

## MEMBER-10 · Estimate permit services with optional setup and training

**Implemented**

**Problem**

Permit work can include application, setup and training tasks. Staff needed the website to explain which services had been selected and how per-person items affected the estimate.

**My contribution / approach**

I implemented the permits estimator with service selections and separate optional setup, training headcount and delivery inputs. I displayed the selection-dependent calculation beside the item choices.

**Acceptance criteria**

- Select a permit service with no optional items and confirm the baseline breakdown.
- Add training for a synthetic number of participants and check that the listed quantity affects its amount.
- Toggle an optional setup or delivery item and remove it again. Only the selected conditions stay in the estimate.

**Evidence and scope**

The authored permit estimator change confirms the interactive implementation. Commercial rates and the actual request funnel are outside the case.

<a name="member-11"></a>

## MEMBER-11 · Make enterprise service categories navigable as tabs

**Implemented**

**Problem**

A single long services page made distinct enterprise service categories feel like a list with no active position. Visitors needed to compare categories within one page.

**My contribution / approach**

I converted the enterprise service controls into tabs and aligned the selected state with the visible service category. The tab layout gives each category its own content area and lets the page remain manageable on smaller displays.

**Acceptance criteria**

- Switch between synthetic or approved categories and confirm the selected tab matches the section shown.
- Move between tabs on a narrow viewport without losing the active category.
- Refresh or return to the default page and confirm it shows a coherent default category.

**Evidence and scope**

The authored enterprise services tab migration records the functional change and visual follow-ups.
