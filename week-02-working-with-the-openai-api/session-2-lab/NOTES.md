# OpenAI API and Application Design Notes

## 1. What happens when temperature is changed from 0.2 to 1.0?

**Temperature** controls the randomness/creativity of the model's responses:

- **0.2 (Low)**: The model is very deterministic and focused. It picks the most likely next word more consistently, resulting in:
  - More predictable, factual responses
  - Better for tasks requiring precision (tutoring, code review, technical explanations)
  - Less variation between runs with the same prompt
  - Similar to how it behaves in the code when `--persona tutor` is used with lower temperature

- **1.0 (Higher)**: The model becomes more creative and exploratory:
  - Introduces more randomness in token selection
  - More varied and diverse responses, even for identical inputs
  - Can be more engaging for creative writing but less reliable for factual tasks
  - Better for brainstorming or creative personas like `interviewer`

**Key insight**: Increasing temperature from 0.2 to 1.0 makes the model more "creative" but less consistent and predictable.

---

## 2. Why should an application not retry every API error?

Not all API errors are retryable. The application must distinguish between:

**Retryable Errors** (temporary, should retry with backoff):
- Rate limiting (429 status code)
- Server errors (5xx)
- Temporary network issues
- Timeouts

**Non-Retryable Errors** (won't succeed on retry):
- Authentication failures (401) - API key is invalid/expired
- Authorization failures (403) - API key lacks permissions
- Invalid request (400) - malformed input, invalid parameters, bad persona name
- Not found (404) - endpoint doesn't exist

**Why no retry for non-retryable errors**:
- Wastes API calls and delays user feedback
- Retrying the same bad request will always fail
- For auth errors, retrying may trigger account lockouts
- Better to fail fast and show the user a meaningful error message
- In the code, `LLMError` and `ConfigurationError` are caught and shown to users without retry

**Best practice**: Implement exponential backoff for retryable errors (429, 5xx, timeouts) but fail immediately for client errors (4xx, auth issues).

---

## 3. Why should the API key not be stored directly in the source code?

**Security risks** of hardcoding API keys:

1. **Version Control Exposure**:
   - Git history records every commit, including keys
   - Even if deleted, keys remain in git history
   - Anyone with repo access (current or future) can use the key
   - Public repositories expose keys to the entire internet

2. **Supply Chain Risk**:
   - Anyone forking/cloning the repo gets the key
   - Third-party dependencies or developers see the key
   - Accidental leaks when sharing code snippets

3. **Operational Risk**:
   - Can't rotate keys without changing code
   - Can't have different keys per environment (dev/staging/prod)
   - Can't have per-user or per-service accounts
   - One key compromise affects the entire application

4. **Compliance Violations**:
   - Most security standards (OWASP, SOC2, PCI-DSS) forbid hardcoded secrets
   - Regulatory failures for applications handling sensitive data

**Best practices** (implemented in the code):
- Store keys in environment variables using `.env` file (with `python-dotenv`)
- `.env` file is added to `.gitignore` so it's never committed
- Different keys can be used per environment/deployment
- Keys can be rotated without code changes
- In production, use secret management services (AWS Secrets Manager, Azure Key Vault, HashiCorp Vault)

---

## 4. Why does conversation history increase token usage?

**Token usage grows** because each API request must include the entire conversation history.

**How it works**:
1. User asks: "What is Python?" (5 tokens)
   - Request: `[{"role": "system", "content": "..."}, {"role": "user", "content": "What is Python?"}]`
   - API counts: system prompt (~50 tokens) + 5 tokens = ~55 tokens billed

2. User asks: "What is JavaScript?" (5 tokens)
   - Request: `[{"role": "system", "content": "..."}, {"role": "user", "content": "What is Python?"}, {"role": "assistant", "content": "Python is..."}, {"role": "user", "content": "What is JavaScript?"}]`
   - API counts: system prompt + first exchange + new question = ~150 tokens billed
   - The same Python question is counted again!

**Why this happens**:
- The model needs context of the conversation to understand follow-up questions
- It doesn't remember previous requests; context must be sent each time
- This enables natural multi-turn conversations but at a cost

**Cost implications**:
- 10-message conversation costs ~5x more than first message alone
- Long conversations become expensive
- This is why the code tracks `total_usage` and shows users `/usage` command
- Users can `/clear` to reset history and save tokens

**Optimization strategies**:
- Implement conversation summarization for long chats
- Archive old messages after certain thresholds
- Allow users to manually clear history
- Limit conversation length by default

---

## 5. What is the main advantage of streaming?

**Streaming** sends the response token-by-token as they're generated, rather than waiting for the complete response.

**Advantages**:

1. **User Experience**:
   - Users see output immediately instead of a blank screen
   - Creates perception of faster response even if total time is the same
   - For long responses, seeing initial text keeps user engaged

2. **Time to First Token (TTFT)**:
   - Without streaming: User waits for entire response (~5-30 seconds for long response)
   - With streaming: User sees first token in ~500ms, then rest arrives
   - Makes the app feel more responsive

3. **Can Cancel Early**:
   - User doesn't have to wait for irrelevant text
   - Can stop generation mid-response if going wrong direction
   - Saves time and tokens

4. **Lower Perceived Latency**:
   - Tokens appear continuously, so app doesn't feel frozen
   - User feedback happens in real-time

**In the code**:
- `--stream` flag enables streaming mode
- `_stream_reply()` collects tokens as they arrive and prints them immediately
- `sys.stdout.flush()` ensures immediate display without buffering
- Non-streaming mode waits for full response before printing

**Trade-off**: Streaming increases complexity (must handle partial responses, error handling mid-stream) but dramatically improves perceived performance for users.

---

## 6. If 10,000 users use your application, what engineering problems might appear?

Scaling from 1 user to 10,000 users creates multiple technical and operational challenges:

### **API Quotas & Rate Limiting**:
- OpenAI has rate limits per API key (requests/minute, tokens/minute)
- 10,000 concurrent users could exceed rate limits
- Solution: Implement queuing, distribute requests over time, use multiple API keys

### **Cost Control**:
- With 10,000 users, API bill becomes significant ($10,000+ monthly possible)
- Need usage monitoring, billing alerts, per-user quotas
- Solution: Track user tokens, implement caps, charge users appropriately

### **Latency & Performance**:
- Single requests might handle 1 user, but 10,000 concurrent requests need infrastructure
- Python CLI doesn't scale; need web backend (Flask, FastAPI, Django)
- Database needed to store conversations, user accounts
- Solution: Deploy on cloud (AWS, GCP, Azure) with auto-scaling

### **State Management**:
- Current code stores session in memory (lost on restart)
- With 10,000 users, need persistent storage (PostgreSQL, MongoDB)
- Conversation history must be retrievable across sessions/devices

### **Authentication & Security**:
- Need user accounts, login systems, permissions
- API keys must not be shared between users
- Rate limiting per user (not global)
- Solution: API authentication (JWT tokens, OAuth), separate key per user or tenant

### **Monitoring & Observability**:
- Need to track errors, latency, API quota usage
- 10,000 users = 10,000 potential failure points
- Solution: Logging (ELK, DataDog), metrics (Prometheus), alerting

### **Availability & Reliability**:
- Downtime affects 10,000 users, not 1
- Need redundancy, failover, backup systems
- API failures must be handled gracefully
- Solution: Load balancing, database replicas, graceful degradation

### **Concurrency Issues**:
- Race conditions in shared state (if multiple processes)
- Database connection pooling needed
- Solution: Use async frameworks, connection pools, distributed locks

### **Example Problems Specific to Current Code**:
1. `main.py` is CLI-only → needs to be a web API (FastAPI/Flask)
2. No database → conversations lost after exit
3. Single API key → can't separate user quotas, security risk
4. No authentication → anyone using same key shares quota
5. No rate limiting → user burst requests could exhaust quota
6. No logging → can't debug issues for 10,000 users
7. Error handling assumes single user → no user-specific error messages
8. No async I/O → blocking requests kill throughput

### **Migration Path**:
- Phase 1: Add FastAPI web layer around LLMService
- Phase 2: Add PostgreSQL for user accounts & conversation history
- Phase 3: Implement per-user API key management & rate limiting
- Phase 4: Add monitoring, logging, alerting
- Phase 5: Deploy to cloud with auto-scaling, load balancing
- Phase 6: Implement caching, queue systems (Redis, RabbitMQ) for load balancing
## Stretch goal: S2 — Save and restore a conversation

I implemented `/save <file>` and `/load <file>` in `main.py`. `/save` dumps
`self.messages` straight to JSON, and `/load` reads a file back in — but
only after checking it's a list of dicts that each have a `role` and a
`content` key. If that check fails, it prints a friendly message and leaves
the current conversation untouched.

**What I learned:**

- The conversation really is just data. Once `self.messages` is a plain list
  of dicts, persisting it is a two-line `json.dump`/`json.load` — the hard
  part isn't the save/load, it's making load *safe*.
- Validating before assigning matters more than I expected. My first
  instinct was to load the JSON and immediately overwrite `self.messages`,
  but that means a bad file wipes the current session before you even know
  it's bad. Checking the shape of the data first, and only replacing
  `self.messages` after it passes, means a corrupt or malformed file can
  never take down an active conversation.
- Not all load failures are the same. A missing file, invalid JSON, and
  valid-JSON-but-wrong-shape are three different problems, and giving each
  one its own message (instead of one generic "couldn't load") makes the
  tool much less frustrating to use.