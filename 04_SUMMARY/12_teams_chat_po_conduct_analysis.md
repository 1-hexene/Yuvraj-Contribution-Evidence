# TEAMS CHAT LOG ANALYSIS: PRODUCT OWNER CONDUCT & TEAM MANAGEMENT FAILURES

**Primary Source File**: `Teams_Full_Chat_Sorted_2026-08-12.txt`  
**Total Log Entries**: 1,552 message blocks across project duration  
**Context**: Evaluation of Yuvraj Chhabra's fulfillment of Product Owner (PO) responsibilities, communication transparency, team collaboration, and contribution equity in UNSW COMP9900 Capstone.

---

## 1. WITHHOLDING CLIENT COMMUNICATIONS & DELAYING SCOPE UPDATES

As the designated Product Owner (PO), Yuvraj was responsible for client communications, meeting scheduling, and immediately relaying client feedback and scope updates to the engineering team. Empirical evidence from the chat logs demonstrates a repeated pattern of withholding emails, delaying meeting notifications, and failing to transmit critical client feedback.

### Incident 1.1: Concealing Client Scope Email & Hostile Confrontation (26 June 2026)
On 26 June 2026, team members discovered that Yuvraj had received emails from the client regarding major scope modifications, but had failed to forward or share the email correspondence with the team. Engineer Zixi Qi had already spent substantial development effort implementing features under the previous scope assumptions before learning of the client's update.

- **Message [738] (2026-06-26 16:18) — Zixi Qi**:
  > *"RIGHT NOW share your email correspondence, everyone of us should know what is happening, and what does the client think..."*

- **Message [742] (2026-06-26 16:24) — Wen Ma**:
  > *"Yuvraj Chhabra Zixi is not happy because this change of scope came a bit late after he finished a lot of hard work. Could you let us know when the client replied so we could potentially inform the tutor..."*

- **Finding**: Rather than sharing client feedback proactively, Yuvraj sat on client emails until team members pressed him after wasted development effort.

### Incident 1.2: Failure to Inform Team of Client Meeting Proposals (1 July 2026)
On 1 July 2026, team members found out that the client had proposed specific meeting times (3 PM yesterday, 1 PM today), but Yuvraj failed to inform the team, causing confusion and scheduling friction.

- **Message [940] (2026-07-01 18:15) — Wen Ma**:
  > *"Yuvraj Chhabra could you keep the team updated whenever the client replies in the future? for example the client proposed 3pm yesterday and 1pm today. I only found out because I asked. it's not that we don't trust your calls. just so everyone can plan ahead and avoid last-minute surprises."*

- **Finding**: Team members were forced to explicitly ask Yuvraj to obtain basic client meeting updates.

### Incident 1.3: Absence of Final Handover Verification & Last-Minute Arrangements (11 August 2026)
On 11 August 2026 (the night of the final report submission), team members asked Yuvraj for an email screenshot proving client handover meeting arrangements for Section 5.2 of the final report.

- **Message [1432] (2026-08-11 22:43) — Wen Ma**:
  > *"Yuvraj Chhabra we need you to update 5.2 handover with any evidence..."*

- **Message [1435] (2026-08-11 22:55) — Wen Ma**:
  > *"yeah any email screenshot would do. please do include one"*

- **Message [1440] (2026-08-11 22:58) — Yuvraj Chhabra**:
  > *"There was no mail regarding final handover meeting as it was discussed in a live meeting but I’ll arrange something😅"*

- **Finding**: Despite acting as PO for 10 weeks, Yuvraj had no official email record or confirmation of the final client handover meeting when completing the final deliverable.

---

## 2. UNWARRANTED HOSTILITY, DEFLECTION, AND THREATENING TEAM MEMBERS

When challenged by teammates on communication delays or lack of transparency, Yuvraj consistently deflected PO accountability, adopted an aggressive tone, and threatened to report team members to course authorities.

### Incident 2.1: Aggressive Response to Legitimate Request for Email Transparency (26 June 2026)
Following Zixi Qi's request to view client email correspondence on 26 June, Yuvraj publicly threatened Zixi on the group chat:

- **Message [739] (2026-06-26 16:20) — Yuvraj Chhabra**:
  > *"[Everyone] If anyone other than Zixi has a problem with they way I am working, please let me know. As of you Zixi Qi, the way you just spoke to me is on teams chat and if you want to further extend this..."*

- **Message [746] (2026-06-26 16:28) — Yuvraj Chhabra**:
  > *"In that case, ill speak to the tutor in the next class and the professor as well with this whole chat as evidence."*

- **Intervention by Teammates [752] (2026-06-26 16:46) — Kshitij Deodhar**:
  > *"Guys come on. We’ve got to be more respectful to each other no one’s going to be hiding anything. I feel like the reason a PO exists in the first place is so that the whole team doesn’t need to worry..."*

- **Finding**: Yuvraj weaponized administrative threats against teammates who requested basic PO transparency, forcing teammates (Kshitij) to step in and restore order.

### Incident 2.2: Unauthorized Force-Pushing to Main to Obscure AI Tool Tags, Refusal to Apologize, and Accusing Teammates (7-11 August 2026)
On 7-8 August 2026, team engineers Zixi Qi and Qiushi Liang discovered that Yuvraj had force-pushed to the shared `main` branch, rewriting commit hashes (rewriting 225 commits in one push and 46 in another) and causing severe merge conflicts across active development branches.

Chat logs reveal that Yuvraj explicitly confessed he force-pushed to strip AI tool tags ("vibe coding tool" signatures) from commit history out of concern for penalties:

- **Message [1259] (2026-08-07 19:31) — Zixi Qi**:
  > *"Guys. Qiushi and I find that a lot of bad commits were pushed into main branch. This has caused massive conflicts which makes it unable to perform pull request from a lot of branches..."*

- **Message [1262] (2026-08-08 00:35) — Zixi Qi**:
  > *"I have found that 2 people have performed force push to main in the past 5 days. One force push contains 46 commits, while the other contains as many as 225 commits. Guys, force push is very dangerous, and will break many things, bringing unexpected consequences. It should never be performed on main branch. Let this be a warning."*

- **Message [1263] (2026-08-08 00:37) — Yuvraj Chhabra**:
  > *"Force push was performed to remove some unwanted commit tags that could lead to possible penalty. Rest assured this pushed was done after fully backing up the repository and pulling all changes while no pull request were active."*

- **Message [1265] (2026-08-08 00:56) — Zixi Qi**:
  > *"I don't think using vibe coding tools will cause penalty. Wen also uses AI tools, like Claude to write his commits. And you did not remove those tags for him. There's no need to hide such things. But force pushing code on github will cause unnecessary trouble to others."*

Instead of acknowledging the disruption or apologizing to teammates whose active work branches were broken, Yuvraj unapologetically justified his actions and asserted his right to force-push:

- **Message [1268] (2026-08-08 01:01) — Yuvraj Chhabra**:
  > *"I felt the need of a force push and I did it safely. So shall anyone with proper safety measures."*

To protect the shared repository from further damage, Zixi Qi configured GitHub branch protection rules disabling force pushes and direct pushes to `main`. Upon discovering he could no longer force push, Yuvraj publicly accused teammates of "messing up repo settings":

- **Message [1330] (2026-08-11 00:56) — Zixi Qi**:
  > *"Yuvraj Chhabra: 'Someone messed up the repo settings' — It's me. I didn't mess up the settings. I set up rules to prevent force push, direct push and unreviewed pull requests to the main branch."*

- **Finding**: Yuvraj disrupted team git history via unauthorized force pushes specifically to hide AI generation tags, refused to apologize when confronted, asserted that force pushes were justified whenever he felt like it, and blamed teammates for enabling standard repository protection rules.

---

## 3. LOW SUBSTANTIVE TECHNICAL OUTPUT & RELIANCE ON AI GENERATION

### 3.1 Message Activity vs Technical Code Contribution
Across the 1,552 messages in the Teams chat log, total message counts per author are as follows:
- **Wen Ma**: 546 messages (35.2%)
- **Yuvraj Chhabra**: 367 messages (23.6%)
- **Kshitij Deodhar**: 311 messages (20.0%)
- **Zixi Qi**: 271 messages (17.5%)
- **Qiushi Liang**: 56 messages (3.6%)

While active in general prose chat, Yuvraj avoided core technical backend, database migration, firmware engineering, and containerization tasks. Engineering workloads were carried by Wen Ma, Zixi Qi, Kshitij Deodhar, and Qiushi Liang.

### 3.2 AI Text Generation for Final Report & Dismissal of Quality Risks (11 August 2026)
During the final report writing on 11 August 2026, teammates observed Yuvraj generating section content using AI tools:

- **Message [1471] (2026-08-11 23:34) — Wen Ma**:
  > *"bro i was watching you generating 5.2 haha"*

- **Message [1474] (2026-08-11 23:35) — Yuvraj Chhabra**:
  > *"me ?"*

When Turnitin scans indicated a high AI detection rate (39%) in the report on submission night, Yuvraj dismissed team concerns rather than helping rewrite text:

- **Message [1508] (2026-08-11 23:47) — Yuvraj Chhabra**:
  > *"even if its high cant do much now..."*

- **Message [1515] (2026-08-11 23:49) — Yuvraj Chhabra**:
  > *"Turnitin checks only plag for the initial submission. The AI checks are done later on 😂"*

- **Finding**: Yuvraj relied on unrefined AI generation for documentation sections and exhibited a dismissive attitude toward academic integrity checks during final submission.

---

## 4. CONCLUSION

The empirical Teams chat transcript establishes that Yuvraj Chhabra:
1. Failed to perform core Product Owner duties by withholding client emails, delaying scope change announcements, and neglecting meeting scheduling.
2. Responded to team requests for transparency with hostility and administrative threats.
3. Delivered disproportionately low core technical contributions while relying on AI generation and dismissing academic quality concerns.
