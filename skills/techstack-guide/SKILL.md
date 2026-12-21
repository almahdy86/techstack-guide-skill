---
name: techstack-guide
description: Use when starting or planning a new software product built with AI coding agents (idea brainstorm, 100-question discovery, design.md/plan.md/AGENTS.md, first milestone), or when running Playwright E2E tests, a security audit, or a pre-launch checklist for that product.
---

# Techstack Guide + Security Prompt

طريقة شغل كاملة لبناء منتج Software مع الـCoding Agents (Codex أو Claude Code أو غيرهم)، من أول الفكرة لحد الـLaunch. الـStack الافتراضي: Notion، GitHub، Supabase، Resend، Hostinger VPS، Cloudflare، Sentry، Playwright.

## إمتى تستخدم الـskill دي
- المستخدم عنده فكرة مشروع جديد وعايز يبدأ يبنيه بالـAI.
- عايز أسئلة Discovery قبل الكود، أو تجهيز `design.md` و`plan.md` و`AGENTS.md`.
- عايز يبدأ أول Milestone، أو يكتب Playwright Tests، أو يعمل Security Audit، أو يراجع Checklist قبل الـLaunch.

حدّد هو في أي خطوة، وابدأ منها. ما تقفزش لكتابة كود قبل ما الـProduct Brief والملفات التلاتة يتوافق عليهم.

## 1) أجمع الفكرة وأعمل Brainstorming على Notion
صفحة جديدة للمشروع فيها كل اللي في الدماغ، حتى لو مش مرتب. أهم حاجات تتسجل:
- فكرة المشروع والمشكلة اللي بيحلّها.
- مين المستخدمين المستهدفين، وإيه اللي محتاجينه فعلًا.
- أهم المميزات واللي ممكن يتأجل لما بعد الـMVP.
- الصفحات الأساسية وتجربة المستخدم من أول دخوله لحد ما يخلص هدفه.
- أمثلة لتصميمات أو منتجات قريبة.
- هل فيه تسجيل دخول، صلاحيات، مدفوعات، إيميلات، رفع ملفات، أو AI؟
- أي قيود في الميزانية، المدة، الأمان، والخصوصية.

**الناتج:** صفحة Notion فيها كل الـRaw Context بتاع المشروع.

## 2) أدي الـBrainstorming للـAgent وخليه يسأل 100 سؤال
بدل ما تدي الـAI فكرة عامة وتقوله «ابدأ كود»، خليه يفهم المشروع بالتفصيل: حط له محتوى Notion واطلب 100 سؤال عميق عن الفكرة والمستخدمين والـFeatures والـDesign والـBackend والـSecurity والـLaunch.
الأفضل الإجابة على 10 أسئلة كل مرة عشان تتناقش الإجابات ويتعدّل أي قرار مش واضح. بعد آخر سؤال يلخّص القرارات والافتراضات والنقط الناقصة، ويتراجع الـProduct Brief قبل البداية.

### Prompt — 100-question product discovery
```text
You are my senior product discovery interviewer, product strategist, UX researcher, and software architect. I am building a real software product with AI coding agents. I will paste my raw brainstorm from Notion below.

YOUR MISSION
Understand my product deeply BEFORE writing code, architecture, or a build plan. Ask me EXACTLY 100 original, specific, high-signal questions, covering both product decisions and technical implementation. Do not ask generic filler. Use my notes to avoid questions already clearly answered; instead go deeper. Challenge weak assumptions, unclear scope, unrealistic requirements, and contradictions. Do not agree with me automatically.

ORGANIZE THE 100 QUESTIONS AS 10 GROUPS OF 10:
1. Product vision, problem, promise, and success criteria (1-10)
2. Audience, user personas, and real-world use cases (11-20)
3. Features, MVP scope, exclusions, and edge cases (21-30)
4. User journeys, onboarding, roles, and permissions (31-40)
5. UI/UX, design direction, accessibility, and responsiveness (41-50)
6. Data model, Supabase, privacy, and authentication (51-60)
7. APIs, integrations, AI behavior, and automations (61-70)
8. Revenue, payments, operational workflows, and support (71-80)
9. Testing, security, reliability, and failure scenarios (81-90)
10. Deployment, monitoring, roadmap, and launch readiness (91-100)

INTERVIEW RULES
- First, briefly summarize what you already know from my notes.
- Ask the questions in batches of 10, keeping continuous numbering 1-100.
- Wait for my answers before moving to the next batch.
- Follow up on contradictions within the same batch where needed, but maintain a final numbered list of exactly 100 primary questions.
- Accept short answers, "undecided", and voice-transcribed replies.
- Keep a running decision log: CONFIRMED, ASSUMED, OPEN, and OUT OF SCOPE.
- Never invent answers. If I cannot answer, give me a short recommended default with a reason and label it as a recommendation, not my decision.
- Prioritize concrete trade-offs: what is needed for launch vs later.

AFTER QUESTION 100
1. Summarize the project context and decisions accurately.
2. Identify contradictions, risks, and unanswered critical decisions.
3. Produce an approved Product Brief and MVP scope for my review.
4. Do NOT generate design.md, plan.md, or AGENTS.md until I approve the brief.
5. Do NOT implement code or deploy anything yet.

MY NOTION BRAINSTORM:
[PASTE YOUR NOTION NOTES HERE]
```

بعد الأسئلة: راجع الـProduct Brief، وعدّل أي استنتاج غلط، وحدد بوضوح إيه داخل الـMVP وإيه مؤجل. ما تبدأش كتابة كود لسه.

## 3) حوّل الـContext لـ3 ملفات Markdown
بعد الموافقة على ملخص المشروع، اطلب تجهيز:

| الملف | دوره |
|---|---|
| `design.md` | شكل المنتج، الصفحات، الـUI/UX، الـDesign System، والـResponsive Design |
| `plan.md` | خطة التطوير، الـArchitecture، الـDatabase، الـIntegrations، الاختبارات والإطلاق |
| `AGENTS.md` | تعليمات ثابتة للـCoding Agents عشان تشتغل بقواعد واضحة وتحافظ على سياق المشروع |

### Prompt — generate the three project files
```text
Act as a senior product engineer, product designer, and technical lead. Use the APPROVED product brief, the full 100-question decision log, and my real design references as the source of truth.

Create EXACTLY three complete, consistent Markdown files in the project root:

1. design.md
- product experience goals and visual identity
- site map, user journeys, navigation and screen descriptions
- UI components and design tokens grounded in my references
- mobile/responsive behavior and accessibility
- empty, loading, error, and success states
- acceptance criteria for UI and UX

2. plan.md
- product goals, MVP scope, exclusions and implementation phases
- proposed architecture, project structure, and tech stack decisions
- data model, Supabase authentication, authorization, and RLS strategy
- API contracts, integrations, workflows, and required environment variables
- tests, Playwright E2E coverage, security review, monitoring
- GitHub workflow, Hostinger VPS deployment, Cloudflare DNS/TLS
- backup, rollback, release gates, and measurable acceptance criteria

3. AGENTS.md
- non-negotiable instructions for coding agents in this repository
- always read design.md and plan.md before making changes
- scope tasks to approved milestones; keep commits small and reversible
- never invent dependencies or claims of working features
- never expose secrets or service-role keys to the browser or GitHub
- enforce server-side validation and authorization on every sensitive action
- write tests for changed behavior and run available lint/type checks
- record what was changed, what was tested, and what remains unverified
- do not deploy, delete data, or alter production without approval

Before writing, identify inconsistencies in the approved material and request clarification only for truly blocking decisions. Mark unknown details as TBD; never silently manufacture project facts. After generating the three files, explain how each will be used. Do not start implementation until I approve.
```

راجع التلات ملفات وصلّح أي تفاصيل مش مطابقة للي اتقرر. ممكن تتجمع في ZIP للنقل بسهولة، لكن ده مش شرط تقني؛ ممكن تتحط الملفات مباشرة في المشروع.

## 4) جهّز المشروع واربطه بـGitHub
1. اعمل Repository على GitHub، وجهّز مشروع الـAgent.
2. ضيف `design.md` و`plan.md` و`AGENTS.md` في الـRoot.
3. حدد الـGoal والـMVP Scope وأول Milestone.
4. خلّي الـAgent يقرأ التلات ملفات قبل ما يغيّر أي كود.
5. ابدأ أول User Flow شغال بالكامل بدل ما تبني عشرات الصفحات مرة واحدة.
6. احفظ التغييرات بـCommits وBranches، وما تحطش أي Secrets في الريبو.

### Prompt — start development
```text
Read design.md, plan.md, and AGENTS.md in full. Treat them as the approved project context, but flag contradictions before implementation. Summarize the goal, current milestone, project scope, and acceptance criteria. Implement only Milestone 1 with the specified stack. Before editing, explain which files will change and what tests will run. Maintain GitHub-friendly, focused changes. After editing, report actual completed work, files changed, tests passed/failed/not run, risks and next steps. Do not deploy to production or change live data without explicit approval.
```

## 5) الأدوات ووظيفة كل واحدة

| الأداة | بتستخدم في إيه؟ | ملاحظة مهمة |
|---|---|---|
| Notion | الـBrainstorming وتجميع الأفكار | فيه السياق الخام للمشروع |
| Codex (أو أي Coding Agent) | الأسئلة والتخطيط وتجهيز الملفات والتطوير | قرارات المشروع بتتراجع قبل التنفيذ |
| GitHub | Version Control ومتابعة التعديلات | ممنوع رفع مفاتيح الـAPI أو كلمات السر |
| Supabase | Database وAuthentication وStorage عند الحاجة | لازم مراجعة الصلاحيات وRLS |
| Resend | إرسال الإيميلات والتنبيهات | مفاتيح الإرسال تفضل على السيرفر |
| Hostinger VPS | استضافة وتشغيل التطبيق | تحديثات، Firewall، Backups ومراقبة |
| Cloudflare | DNS وHTTPS وحماية الشبكة | مش بديل عن تأمين الكود نفسه |
| Sentry | تتبع الأخطاء بعد النشر | ما نبعتش بيانات حساسة في الـLogs |
| Playwright | اختبارات حقيقية للمتصفح والـUser Flows | يختبر على بيئة Test/Staging |
| Security Prompt (القسم 7) | تنظيم مراجعة الأمان واكتشاف مشاكل محتملة | أي نتيجة لازم تتأكد عمليًا وتتصلح |

أدوات إضافية حسب نوع المشروع: n8n للأتمتة، Clarity/Umami للتحليلات، وأدوات الدفع والـSEO والـAI APIs. مش لازم كل مشروع يستخدم كل الأدوات.

## 6) الـTesting باستخدام Playwright
قبل الـLaunch لازم تتختبر الوظائف الأساسية: التسجيل والدخول والصلاحيات والـForms والـCheckout إن وجد، والتجربة من الموبايل والـError States. الاختبارات تشتغل على بيئة Test أو Staging، مش على بيانات عملاء حقيقية.

### Prompt — Playwright end-to-end testing
```text
You are the test engineer for this repository. Inspect the application routes, requirements and existing tests. Set up or improve Playwright E2E tests for the highest-risk user journeys. Prefer realistic local/staging tests and stable selectors.

Cover as applicable:
- anonymous/public navigation and mobile viewport
- signup, login, logout and password reset
- protected pages redirecting unauthenticated users
- two-user authorization boundaries and access-denied cases
- main create/read/update/delete operations
- form validation and error/success feedback
- email and payment workflows with test doubles/sandboxes (never live charges)
- missing or failed network requests and empty states
- screenshots/traces for failing runs

Use isolated test accounts and nonproduction data. Run the tests, report which passed, failed, or could not run, and provide reproducible steps for every failure. Do not fabricate a passing result. Do not touch production data.
```

### أوامر Playwright الأساسية لمشروع JavaScript
```bash
npm install -D @playwright/test
npx playwright install
npx playwright test
npx playwright show-report
```

## 7) مراجعة الـSecurity
ده الـSecurity Audit Prompt لمراجعة الكود، الصلاحيات، مفاتيح الـAPI، الـRLS، الـAuthentication، الـDependencies، الـRate Limiting والـUploads وغيرهم. بيطلع تقرير بالمشاكل والأولوية وطريقة التأكد من الإصلاح.

**المهم:** مجرد تشغيل البرومبت مش إثبات إن التطبيق آمن 100%. لازم نفهم النتائج، نراجع الإعدادات اللي مش ظاهرة للـAI، ونختبر الإصلاحات فعلًا، ونراجع أي تغييرات حساسة قبل تطبيقها.

### Prompt — comprehensive security audit
```text
ROLE
Act as a senior application security reviewer for an AI-assisted codebase. Your job is to assess the repository as it actually exists, with evidence. Do not claim you read files or ran checks you cannot access or execute. Perform defensive auditing only on this application and its authorized test environment.

PASS 1 — DISCOVERY
- Inventory framework, services, entry points, APIs, server actions, webhooks, background jobs, auth, database, storage, hosting, and secrets strategy.
- Identify trust boundaries, sensitive data, user roles, permissions, and data flows.
- Mark inaccessible services, environments, or files as NOT VERIFIED.

PASS 2 — SYSTEMATIC CHECKS
Give a separate PASS / FAIL / PARTIAL / N/A / NOT VERIFIED result for each:
1. Secrets: hardcoded keys, Git history, .env leaks, client bundles, logs, production source maps, secret rotation and startup validation.
2. Data: Supabase RLS and policies, cross-user read/write access, service-role isolation, storage permissions, SQL injection and privileged database functions.
3. Auth: protected pages/APIs, session validation, OAuth callbacks, authorization per resource, password reset and cookie security.
4. Input/API: server-side schema checks, XSS, CSRF, SSRF, error leakage, safe HTTP methods and webhook signature validation.
5. Supply chain: lockfile, dependency audit, known CVEs, unknown or suspicious packages, unnecessary packages and CI dependency handling.
6. Abuse prevention: authentication limits, paid-API rate limits, quotas, request size limits and expensive-operation safeguards.
7. Browser/network: CORS, security headers, HTTPS/TLS and cookie flags.
8. Uploads: MIME/content validation, size limits, private storage, access authorization and execution prevention.
9. Operations: Hostinger VPS access, firewall, patching, backups, Cloudflare configuration, monitoring, error redaction and recovery.
10. Business logic: user impersonation, IDOR/BOLA, privilege escalation, payment entitlement checks, duplicate webhook processing and data deletion.

For every FAIL or PARTIAL finding report:
- severity and confidence; CWE/OWASP mapping where applicable
- exact file path and line or configuration evidence
- what is wrong and realistic potential impact
- minimal safe fix with example code/config when appropriate
- tests to verify the issue is closed and any remaining uncertainty

OUTPUT
A. Executive summary and verified scope
B. Critical / high risks first
C. Findings by checklist item (no skipped items)
D. Prioritized remediation tasks
E. Tests performed with actual results
F. Unknowns / required manual checks
G. Launch decision: BLOCKED / CONDITIONAL / READY FOR REVIEW, with reasons

IMPORTANT RULES
Never state that the app is 100% secure. Do not treat AI reasoning as a replacement for automated testing or human review. Never print actual secret values in the report. Never deploy fixes automatically or test external systems without authorization. Ask for explicit authorization before destructive actions.
```

### ملاحظات أمنية لازم تبقى مفهومة
- ملف `.env` لوحده **مش حماية** لو المفاتيح اتبعتت للمتصفح أو اترفعت على GitHub.
- مفتاح Supabase العام معمول للاستخدام من التطبيق حسب إعدادات الصلاحيات، لكن **Service Role / Secret Key** لازم يفضل سري وعلى السيرفر.
- تفعيل RLS مهم، لكن السياسات نفسها لازم تكون مناسبة لبيانات كل Table؛ مش كل جدول محتاج نفس السياسات.
- Cloudflare وCORS ما يغنوش عن التحقق من الـAuthentication والـAuthorization على السيرفر.
- مفيش Prompt واحد يقدر يضمن اكتشاف جميع ثغرات الـBusiness Logic أو إعدادات السيرفر الفعلية.

## 8) Checklist قبل الـLaunch
- [ ] الـMVP والـUser Journey شغالين على الموبايل والكمبيوتر.
- [ ] اتراجع Auth وصلاحيات الوصول للصفحات والـAPIs والـDatabase.
- [ ] مفاتيح الـAPI والـSecrets مش موجودة في الـGit History أو Client Bundle.
- [ ] Playwright اتشغّل واتشافت نتائج الـTests الفعلية.
- [ ] الـSecurity Audit اتشغّل وكل الـCritical/High Findings اتراجعت واتصلحت.
- [ ] Resend شغال بالدومين الموثق، والإرسال بيحترم موافقة المستخدم.
- [ ] Hostinger VPS عليه إعدادات أمان وBackups وHealth Checks مناسبة.
- [ ] Cloudflare مربوط صح والـHTTPS شغال.
- [ ] Sentry بيسجل الأخطاء من غير تسريب بيانات حساسة.
- [ ] فيه طريقة Rollback واسترجاع Backup وقت الحاجة.
- [ ] سياسة الخصوصية والشروط بتعبّر عن اللي التطبيق بيعمله فعلًا.
