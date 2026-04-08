# User & Agent Workflow Guide

## Overview

In an agent-driven repository, the **human's role shifts from writing code to designing systems, setting constraints, and validating outcomes**. The agent does the implementation work.

## The Mental Model

**Traditional Development:**
```
Human writes code → Human reviews code → Merge
```

**Agent-Driven Development:**
```
Human defines intent → Agent implements → Agent self-reviews → 
Human validates outcome → Merge
```

---

## Feature Development Flow

### Scenario 1: Building a New Feature

#### User's Role: Define Intent

**Step 1: Initial Prompt (High-Level)**
```
User: "We need to add a password reset feature for users who forget 
their password. It should send an email with a reset link that expires 
after 1 hour."
```

**What the agent does:**
1. Reads `AGENTS.md` to understand where to look
2. Navigates to `docs/product-specs/index.md` to see similar features
3. Checks `ARCHITECTURE.md` to understand which domain this belongs to (Auth)
4. Reviews `docs/design-docs/core-beliefs.md` for foundational principles

**Step 2: Agent Asks Clarifying Questions**
```
Agent: "I'll create a password reset feature in the Auth domain. 
Before I start, I have a few questions:

1. Should the reset link be single-use or allow multiple attempts?
2. What should happen if a user requests multiple reset links?
3. Should we rate-limit reset requests?
4. Do we need to notify users when their password is successfully reset?"
```

**Step 3: User Provides Specifics**
```
User: "Good questions:
1. Single-use only - once clicked, it's invalid
2. Invalidate previous links when a new one is requested
3. Yes - max 3 requests per hour per email
4. Yes - send confirmation email after successful reset"
```

**Step 4: Agent Creates Product Specification**

The agent automatically:
1. Creates `docs/product-specs/password-reset.md` with:
   - User story
   - Acceptance criteria
   - Success metrics
   - Technical requirements
   - Security considerations

2. Updates `docs/product-specs/index.md` to include the new spec

**Step 5: Agent Creates Execution Plan**

The agent creates `docs/exec-plans/active/password-reset-implementation.md`:
```markdown
# Execution Plan: Password Reset Feature

## Phases
1. Create data models (PasswordResetToken)
2. Implement service layer (request, validate, reset)
3. Add API endpoints
4. Create email templates
5. Add UI components
6. Write tests
7. Add observability

## Progress: 0/7 phases complete
```

**Step 6: Agent Implements**

The agent works through each phase:

```
Agent: "I'm starting implementation. I'll work through the phases 
in the execution plan. First, I'm creating the data models in the 
Auth domain's types layer..."

[Agent reads relevant docs:]
- ARCHITECTURE.md (to follow layer structure)
- docs/design-docs/core-beliefs.md (to apply principles)
- docs/SECURITY.md (to ensure security patterns)
- docs/references/zod-llms.txt (for schema validation)

[Agent creates files:]
- src/domains/auth/types/password-reset.types.ts
- src/domains/auth/types/password-reset.schema.ts
- src/domains/auth/repo/password-reset.repo.ts
- src/domains/auth/service/password-reset.service.ts
- src/domains/auth/runtime/password-reset.routes.ts
- src/domains/auth/ui/PasswordResetForm.tsx
- tests/domains/auth/service/password-reset.test.ts

[Agent updates documentation:]
- docs/exec-plans/active/password-reset-implementation.md (progress)
- docs/QUALITY_SCORE.md (adds initial grade)
```

**Step 7: Agent Self-Reviews**

Before opening a PR, the agent:
1. Runs linters to check architectural compliance
2. Runs tests to verify coverage
3. Reviews own code for adherence to core beliefs
4. Checks that all documentation is updated
5. Validates observability instrumentation

**Step 8: Agent Opens Pull Request**

The PR includes:
- All implementation code
- All tests
- Updated product spec
- Updated execution plan
- Updated quality score
- Updated architecture docs (if needed)

**Step 9: Human Validates Outcome**

```
User reviews the PR by:
1. Reading the product spec - does it match intent?
2. Checking the execution plan - is progress tracked?
3. Testing the feature manually (optional)
4. Reviewing quality score - meets standards?
5. Approving or requesting changes
```

**Example validation prompt:**
```
User: "I tested the password reset flow. It works well, but I noticed 
the reset email doesn't mention the 1-hour expiration time. Can you 
add that to the email template?"
```

**Step 10: Agent Iterates**
```
Agent: "Good catch. I'll update the email template to include the 
expiration time."

[Agent updates email template]
[Agent pushes new commit to PR]
[Agent responds to review comment]
```

**Step 11: Merge**
```
User: "LGTM, merge it."

[Agent can self-merge if configured, or waits for human]
```

**Step 12: Agent Post-Merge Cleanup**
```
[Agent automatically:]
- Moves execution plan from active/ to completed/
- Updates quality scorecard
- Closes any related tracking issues
```

---

## Scenario 2: Fixing a Bug

#### User Reports Bug

**User Prompt:**
```
User: "Users are reporting that password reset emails aren't arriving. 
Can you investigate and fix this?"
```

#### Agent Investigation Flow

**Step 1: Agent Gathers Context**
```
Agent: "I'll investigate the password reset email issue. Let me check:

[Agent reviews:]
- Code: src/domains/auth/service/password-reset.service.ts
- Logs: Using observability stack (mentioned in RELIABILITY.md)
- Tests: Checking if email sending is tested

I found the issue: The email service is throwing errors when the 
SMTP server is unavailable, but we're not handling the error or 
retrying. The error is being logged but the user never gets the email.

I'll implement:
1. Retry logic (3 attempts with exponential backoff)
2. Better error handling
3. User-facing error message if all retries fail
4. Alerting for email service failures

Should I proceed with this fix?"
```

**Step 2: User Confirms Approach**
```
User: "Yes, that makes sense. Also add a fallback - if email fails 
after retries, store the reset token and show the user a message to 
contact support."
```

**Step 3: Agent Implements Fix**
```
Agent working on password reset email fix...

[Creates/updates:]
- src/domains/auth/service/password-reset.service.ts (retry logic)
- src/shared/email/email-client.ts (exponential backoff)
- src/domains/auth/runtime/password-reset.routes.ts (error handling)
- tests/domains/auth/service/password-reset.test.ts (new test cases)

[Updates documentation:]
- docs/exec-plans/tech-debt-tracker.md (removes this issue)
- docs/RELIABILITY.md (documents retry pattern)

[Validates:]
- All tests pass
- Architectural compliance maintained
- Observability instrumented
```

**Step 4: Agent Opens PR with Bug Report**
```
Agent: "I've opened PR #123 with the fix. Here's what I did:

**Problem**: Email service failures caused reset emails not to send
**Root Cause**: No retry logic or error handling
**Solution**: 
- Added retry logic (3 attempts, exponential backoff)
- Graceful degradation (show contact support message)
- Alerting for monitoring team

**Testing**:
- Added integration tests for email failures
- Tested retry logic with mock SMTP server
- Coverage increased from 85% to 92% in auth service

Ready for review."
```

---

## Scenario 3: Refactoring/Improving Code Quality

#### User Identifies Tech Debt

**User Prompt:**
```
User: "The billing domain has a quality score of C+. We need to 
improve it to at least a B before our next release. Focus on test 
coverage and fixing the architectural violation."
```

#### Agent Improvement Flow

**Step 1: Agent Analyzes Current State**
```
Agent: "I've reviewed docs/QUALITY_SCORE.md for the Billing domain.

Current issues:
1. Service layer has architectural violation (direct cross-domain import)
2. Test coverage at 78% (need 80% for B grade)
3. Runtime layer missing observability on some endpoints

I'll create an execution plan to address these."
```

**Step 2: Agent Creates Improvement Plan**
```
[Agent creates docs/exec-plans/active/billing-quality-improvement.md]

Plan includes:
- Phase 1: Fix architectural violation (HIGH PRIORITY)
- Phase 2: Add missing tests to reach 80% coverage
- Phase 3: Add observability to runtime endpoints
- Phase 4: Validate performance SLOs
```

**Step 3: Agent Executes Incrementally**

The agent opens MULTIPLE small PRs:

```
PR #124: Fix architectural violation in billing service
PR #125: Add tests for invoice generation edge cases
PR #126: Add OpenTelemetry spans to payment endpoints
PR #127: Update quality score for Billing domain
```

**Each PR is small, focused, and easy to review.**

**Step 4: User Reviews Progress**
```
User: "Good progress. I approved PRs #124-126. For #127, can you also 
add integration tests for the refund flow? That's been a pain point."
```

**Step 5: Agent Adds Requested Work**
```
Agent: "Added integration tests for refund flow in PR #127. Coverage 
now at 82%, Billing domain grade upgraded to B."
```

---

## Scenario 4: Maintaining Documentation

#### Automated Doc Gardening

**Daily Agent Task:**
```
[Scheduled task runs automatically]

Agent: "Running daily documentation audit...

Found issues:
1. docs/design-docs/api-versioning.md - last updated 45 days ago
2. docs/product-specs/user-onboarding.md - references removed code
3. ARCHITECTURE.md - missing new Analytics domain

Creating fix PRs..."
```

**Agent Creates PRs:**
```
PR #128: Update API versioning doc (verified current)
PR #129: Update user onboarding spec (remove stale references)
PR #130: Add Analytics domain to architecture doc
```

**User Reviews:**
```
User: "Auto-merge #128 and #130. For #129, the onboarding flow 
actually changed last month - can you update the spec to reflect 
the new flow?"
```

---

## Scenario 5: Complex Multi-Phase Initiative

#### User Initiates Large Project

**User Prompt:**
```
User: "We're migrating from Stripe to a multi-provider payment system 
(Stripe + PayPal). This is a major change that will take several weeks. 
Create an execution plan."
```

#### Agent Planning Flow

**Step 1: Agent Creates Detailed Plan**
```
Agent: "This is a significant architectural change. I've created an 
execution plan at docs/exec-plans/active/multi-provider-payments.md

High-level phases:
1. Design provider abstraction layer
2. Implement Stripe adapter (refactor existing code)
3. Implement PayPal adapter
4. Add provider selection logic
5. Migration strategy for existing customers
6. Testing and validation
7. Gradual rollout (feature flags)

Estimated timeline: 6-8 weeks
Risk areas: Data migration, provider API differences

Should I proceed with Phase 1 (design), or do you want to review 
the plan first?"
```

**Step 2: User Reviews and Refines**
```
User: "Good plan. Before you start implementation, let's discuss the 
provider abstraction layer. Create a design doc with:
- Interface design
- How we'll handle provider-specific features
- Error handling strategy
- Testing approach

Don't implement yet - I want to review the design first."
```

**Step 3: Agent Creates Design Doc**
```
Agent: "I've created docs/design-docs/payment-provider-abstraction.md

The design includes:
- Common PaymentProvider interface
- Provider-specific adapters pattern
- Feature capability negotiation
- Unified error handling
- Retry and idempotency strategies

Alternatives considered:
- Single provider with manual failover (rejected - not flexible)
- Direct API usage (rejected - too coupled)

Ready for review."
```

**Step 4: Iterative Review and Implementation**
```
User: "I reviewed the design doc. Two changes:
1. Add webhook handling to the interface
2. Include provider selection strategy (user preference vs automatic)

Once updated, proceed with implementation."

Agent: "Updated design doc. Starting Phase 1 implementation..."

[Over the next few weeks:]
- Agent implements phase by phase
- Opens PRs for each phase
- Updates execution plan progress
- User reviews and approves each phase
- Agent handles feedback and iterations
```

---

## Key Prompting Patterns

### ✅ Good User Prompts

**High-level with intent:**
```
"Add a feature that lets users export their data as CSV. It should 
include all their account history and comply with GDPR."
```

**Outcome-focused:**
```
"The checkout page is too slow. Improve the performance to under 2 
seconds on P95."
```

**Constraint-focused:**
```
"Refactor the auth system to use OAuth, but maintain backward 
compatibility with existing password-based users."
```

**Quality-focused:**
```
"Bring the Analytics domain up to a B grade. Focus on test coverage 
and observability first."
```

### ❌ Poor User Prompts

**Too prescriptive (micromanaging):**
```
"In file auth.service.ts, on line 47, change the variable name from 
'user' to 'currentUser' and add a comment explaining why."
```
*Why bad: Agent should determine implementation details*

**Too vague:**
```
"Make it better."
```
*Why bad: No clear success criteria*

**Asking agent to write docs manually:**
```
"Write a product spec for the new feature."
```
*Why bad: Agent should create docs as part of feature implementation*

**Implementation without context:**
```
"Add this code to the repository: [paste code]"
```
*Why bad: Bypasses agent's understanding of architecture*

---

## Agent Self-Prompting (Internal)

When working, the agent asks itself:

1. **Where does this belong?**
   - "Checking ARCHITECTURE.md... this is Auth domain, Service layer"

2. **What constraints apply?**
   - "Reading docs/SECURITY.md... must validate all inputs"
   - "Reading core-beliefs.md... must parse at boundaries"

3. **What documentation needs updating?**
   - "Need to update product spec, execution plan, quality score"

4. **Am I following patterns?**
   - "Checking similar features... using same observability patterns"

5. **Can I validate this myself?**
   - "Running linters... running tests... checking coverage..."

---

## The Human's New Responsibilities

In agent-driven development, humans focus on:

### 1. **Setting Intent and Constraints**
```
"Build X feature with Y constraints, optimizing for Z outcome"
```

### 2. **Validating Outcomes**
```
"Does the implemented feature match my intent?"
"Is the quality acceptable?"
"Are there edge cases missed?"
```

### 3. **Making Judgment Calls**
```
"Should we support this edge case or document it as out of scope?"
"Is this performance acceptable for our users?"
"Should we ship now or wait for more polish?"
```

### 4. **Defining Architecture and Quality Standards**
```
"This is how our domains should be structured"
"This is our minimum quality bar"
"These are our core principles"
```

### 5. **Escalation Handling**
```
When agent says: "I can't proceed without deciding X"
Human provides: Strategic direction on X
```

---

## Escalation Patterns

### When Agent Should Ask for Help

**Ambiguous Requirements:**
```
Agent: "The spec says 'users can customize their dashboard' but 
doesn't specify what's customizable. Should I allow:
a) Rearranging widgets only
b) Adding/removing widgets
c) Custom widget creation
Please clarify the scope."
```

**Architectural Decisions:**
```
Agent: "Implementing real-time notifications requires choosing between:
1. WebSockets (bidirectional, more complex)
2. Server-Sent Events (simpler, one-way)
3. Polling (simplest, less efficient)

This is an architectural decision. Which approach aligns with our 
system goals?"
```

**Security Concerns:**
```
Agent: "I've identified a security concern: storing API keys in the 
database. Should I:
a) Encrypt them (need encryption key management)
b) Use environment variables (less flexible)
c) External secrets manager (more complex)

This has security implications - please advise."
```

**Performance Tradeoffs:**
```
Agent: "The current implementation is slow (3s) but correct. I can 
optimize to <1s by caching, but it would add staleness of up to 5 
minutes. Is this acceptable?"
```

---

## Example: Full Feature Flow (Detailed)

Let's walk through adding "User Profile Photos" feature end-to-end.

### Initial Prompt
```
User: "Let users upload profile photos. Should be secure, performant, 
and handle different image sizes."
```

### Agent's Work Flow

**1. Read Navigation (AGENTS.md)**
```
[Agent reads AGENTS.md]
- This is Users domain feature
- Need to check product-specs/ for similar features
- Need to check SECURITY.md for file upload patterns
- Need to check docs/references/design-system-reference.md for UI patterns
```

**2. Gather Context**
```
[Agent reads:]
- docs/product-specs/user-profile.md (existing user features)
- docs/design-docs/file-storage.md (S3 pattern)
- docs/SECURITY.md (file upload validation)
- ARCHITECTURE.md (Users domain structure)
```

**3. Ask Clarifying Questions**
```
Agent: "I'll implement user profile photos. Questions:

1. What file formats should we accept? (jpg, png, gif, webp?)
2. What's the maximum file size?
3. Should we generate thumbnails for different sizes?
4. Can users upload from URL or file upload only?
5. Do we need moderation (offensive content detection)?
6. What happens to old photo when new one uploaded?

Based on existing docs, I'm assuming:
- Store in S3 (per our file-storage design doc)
- CDN delivery (per existing pattern)
- Validate file type and size (per security doc)"
```

**4. User Provides Details**
```
User: "Good assumptions. Answers:
1. jpg, png only
2. 5MB max
3. Yes - generate 3 sizes: thumbnail (100px), medium (400px), large (800px)
4. File upload only for now
5. Not yet - mark as future consideration
6. Delete old photo from S3

Also ensure GDPR compliance - users can delete their photo."
```

**5. Agent Creates Documentation**
```
[Agent creates docs/product-specs/profile-photos.md with:]
- User story
- Acceptance criteria (file formats, sizes, storage, etc.)
- Success metrics (upload success rate, performance)
- Security requirements (validation, size limits)
- GDPR compliance (deletion)
- Technical design (S3, thumbnails, CDN)

[Agent creates docs/exec-plans/active/profile-photos.md with:]
- Phase 1: Backend (upload, validation, storage)
- Phase 2: Image processing (thumbnail generation)
- Phase 3: Frontend (upload UI, display)
- Phase 4: Testing
- Phase 5: GDPR compliance (deletion)
```

**6. Agent Implements (Phase by Phase)**

Phase 1 - Backend:
```
[Agent creates:]
- src/domains/users/types/profile-photo.types.ts
- src/domains/users/types/profile-photo.schema.ts
  ↳ Uses Zod for validation (per core-beliefs.md)
  
- src/domains/users/repo/profile-photo.repo.ts
  ↳ S3 upload/delete logic
  ↳ 100% test coverage (per quality requirements)
  
- src/domains/users/service/profile-photo.service.ts
  ↳ Business logic: validate, process, store
  ↳ Error handling per RELIABILITY.md
  ↳ OpenTelemetry instrumentation
  
- src/domains/users/runtime/profile-photo.routes.ts
  ↳ POST /api/users/me/photo (upload)
  ↳ DELETE /api/users/me/photo (delete)
  ↳ Rate limiting per SECURITY.md

[Agent updates:]
- docs/exec-plans/active/profile-photos.md (Phase 1 complete)
- docs/QUALITY_SCORE.md (initial grade for new code)
```

Phase 2 - Image Processing:
```
[Agent creates:]
- src/shared/image-processing/resize.service.ts
  ↳ Sharp library for resizing
  ↳ Generates 3 sizes as specified
  
[Agent updates:]
- src/domains/users/service/profile-photo.service.ts
  ↳ Calls resize service after upload
  ↳ Stores all 3 sizes in S3

[Agent tests:]
- Image quality after resize
- Performance of resize operation
- Error handling for corrupted images
```

Phase 3 - Frontend:
```
[Agent creates:]
- src/domains/users/ui/ProfilePhotoUpload.tsx
  ↳ File picker component
  ↳ Preview before upload
  ↳ Progress indicator
  ↳ Error handling
  
- src/domains/users/ui/ProfilePhoto.tsx
  ↳ Display component with responsive sizes
  ↳ Lazy loading
  ↳ Placeholder for missing photo

[Agent tests:]
- Component renders correctly
- Upload flow works
- Error states display properly
```

**7. Agent Self-Reviews**
```
[Agent runs:]
- npm run lint:architecture ✅
- npm run test ✅ (coverage: 94%)
- npm run lint ✅
- Check: All docs updated ✅
- Check: Observability instrumented ✅
- Check: Security patterns followed ✅
```

**8. Agent Opens PR**
```
Agent: "I've completed the Profile Photos feature.

**PR #145: Add User Profile Photos**

Implementation includes:
- ✅ Upload/delete endpoints
- ✅ Image validation (format, size)
- ✅ Thumbnail generation (3 sizes)
- ✅ S3 storage with CDN
- ✅ GDPR-compliant deletion
- ✅ Frontend upload UI
- ✅ Responsive display component

Documentation updated:
- Product spec: docs/product-specs/profile-photos.md
- Execution plan: docs/exec-plans/active/profile-photos.md
- Quality score: Users domain coverage now 89%

Tests: 94% coverage, all passing
Performance: Upload completes in <2s (P95)
Security: All validation in place per SECURITY.md

Ready for review. I'll respond to feedback and iterate as needed."
```

**9. Human Review**
```
User: "Tested the feature - works great! Two things:

1. Can you add a loading skeleton for the profile photo while it loads?
2. The upload button should be disabled while upload is in progress

Make those changes and it's good to merge."
```

**10. Agent Iterates**
```
Agent: "Updated PR #145:

Changes:
- Added loading skeleton component
- Disabled upload button during upload
- Added test for loading states

Pushed new commit, tests passing."
```

**11. Merge and Cleanup**
```
User: "Perfect, merge it."

[Agent merges PR]

[Agent automatically:]
- Moves docs/exec-plans/active/profile-photos.md → completed/
- Updates docs/QUALITY_SCORE.md (final grade)
- Closes related issue #89 ("Users want profile photos")
- Updates product-specs index
```

---

## Summary: The New Development Loop

```
1. Human: Define WHAT and WHY
   ↓
2. Agent: Ask clarifying questions
   ↓
3. Human: Provide specifics
   ↓
4. Agent: Create docs (spec, plan)
   ↓
5. Agent: Implement in phases
   ↓
6. Agent: Self-review
   ↓
7. Agent: Open PR with everything
   ↓
8. Human: Validate outcome
   ↓
9. Agent: Iterate on feedback
   ↓
10. Human or Agent: Merge
   ↓
11. Agent: Post-merge cleanup
```

**Human time spent:** 
- Initial: 5 minutes (defining intent)
- Review: 10-15 minutes (validating outcome)
- **Total: ~20 minutes**

**Agent time spent:**
- Implementation: Hours (but happens asynchronously)
- Human doesn't wait - works on other things

**Result:**
- 10x productivity increase
- Higher quality (enforced standards)
- Better documentation (auto-generated)
- Architectural consistency (mechanical enforcement)

This is how you build software at agent speed! 🚀
