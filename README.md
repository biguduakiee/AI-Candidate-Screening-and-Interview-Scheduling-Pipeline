# AI-Candidate-Screening-and-Interview-Scheduling-Pipeline

An automated first-round screening workflow for recruiters, recruiting firms, and HR teams. It catches applications through a webhook, reads each CV through an API, pulls the live job rubric from Notion through MCP, scores the candidate with Gemini AI, and sends the right email, all without a recruiter doing manual or repetitive tasks.

**The Problem**

A single job post can bring in hundreds of applications. Recruiters then:

- Open and read every CV by hand.
- Score candidates inconsistently, because the 5th CV gets more attention than the 95th.
- Write the same invitation and decline emails again and again.
- Update tracking sheets manually.
- Lose good candidates who accept other offers while waiting for a reply.
  
**The Solution**

Every application triggers the pipeline automatically. The CV is read, scored against the same rubric every time, logged, and answered within minutes. Borderline candidates go to a human instead of being decided by the AI.

**Who It Is For**

- Recruiters and recruiting firms handling high application volumes.
- In-house HR teams running first-round screening.
- Hiring managers who need a consistent, auditable shortlist.
  
**Value Delivered**

- Faster replies to every applicant.
- Consistent scoring against one shared rubric.
- Less repetitive work: no manual CV reading for the first pass, no hand-written invitation or decline emails, no manual logging.
- An audit trail of every candidate, score, and decision.
  
**How It Works**

1. Custom Webhook: Receives the application (name, email, job title, CV link).
2. HTTP (PDF.co API): Converts the CV PDF to text.
3. MCP Client – Call a tool (Notion search): Finds the matching job in the Notion Jobs database.
4. MCP Client – Call a tool (Notion fetch): Retrieves the job requirements and scoring rubric.
5. Google Gemini AI: Scores the CV against the rubric and returns structured JSON.
6. Google Sheets – Add a Row: Logs every candidate, score, and summary.
7. Router: Splits candidates into three paths by score.
8. Gmail – Interview Invitation: Invites strong candidates, with day, date, time, and venue.
9. Gmail – Review Alert: Sends borderline candidates to a recruiter for a human decision.
10. Gmail – Decline: Sends a polite decline to low-scoring candidates.
11. Error Route: PDF.co Gmail alert, then Skip.
12. Error Route: Gemini Gmail alert, then Skip.
    
**Tech Stack**

- Make	Automation platform
- Webhook	Intake trigger
- PDF.co API (through Make's HTTP module)	CV text extraction
- Notion + MCP	Live job requirements and rubric
- Google Gemini AI	CV scoring
- Google Sheets	Candidate log
- Gmail	Candidate and recruiter emails

**Scoring Rubric (Example)**

- Criterion	Points
- Relevant experience	40
- Written communication and CV presentation	20
- Tools and technical skills	20
- Education and training	10
- Clear career progression	10
- Total	100

**Score and Action**

- 75 and above	Interview invitation
- 50–74	Manual review by a recruiter
- Below 50	Polite decline

Because the rubric lives in Notion, HR can change the criteria without editing the scenario.

**Setup**

1. Notion: Create a Jobs database with the columns Name (job title), Requirements, and Rubric. Add at least one job row.

2. Make: Create a new scenario and import the blueprint from blueprint/ (or rebuild it from the module table above).

3. Webhook: Create a custom webhook and use its address as the destination for your application form.

4. PDF.co: Create an account and add your API key as an x-api-key header in the HTTP module.

5. MCP Client: Create a connection to the Notion MCP server (https://mcp.notion.com/mcp) and sign in with Notion.

6. Gemini: Create an API key in Google AI Studio and add it as a connection.

7. Google Sheets and Gmail: Connect your Google account and select your spreadsheet.

8. Email Templates: Copy the text from email-templates/ into each Gmail module and fill in your interview details.

9. Test, then Activate: Send a test application, check the run in History, and switch the scenario on.

**Example Test Request**

curl -X POST "YOUR_WEBHOOK_URL" \
-H "Content-Type: application/json" \
-d '{"name":"Test Candidate","email":"you@example.com","job_title":"Your Job Title","cv_url":"https://example.com/cv.pdf"}'

**Error Handling**
- The two modules most likely to fail, PDF.co and Gemini, each have an error route that emails the recruiter the candidate details and the error message, then skips that bundle.
- No applicant is silently lost, and the scenario is not switched off by repeated failures.

**Limitations and Responsible Use**

- AI scoring supports hiring decisions and does not replace them. Borderline candidates go to a human, and declines should be reviewed before real use.
- Scores are only as good as the rubric. Review it for fairness and relevance to the role.
- Handle applicant data according to the privacy rules that apply to you.
  
**Project status:** Completed






