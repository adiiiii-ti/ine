# Web Application Penetration Testing CTF 2

**Platform:** INE Security  
**Course / Certification:** eCPPT (Certified Professional Penetration Tester)  
**Category:** Web Application Penetration Testing  
**Difficulty:** Easy-Medium  
**Date Completed:** 2026-12-11  
**Flags Captured:** 4/4 ✅  

---

## 📝 Objective / Summary

This Skill Check lab tests client-side code review, authentication/authorization weaknesses, SQL Injection (SQLi), and Insecure Direct Object Reference (IDOR) discovery against `http://target.ine.local`. Every step below is documented in strict chronological order with payloads, explanations, and screenshots for **eCPPT exam reference**.

**Assessment Progression:**
- **Task 1 (Flag 1):** Inspect the client-side HTML/JavaScript source of the **About CTF** page (`/about-ctf?total_flags=4`), identify the insecure `eval()` function operating on a URL parameter, and capture **Flag 1**.
- **Task 2 (Flag 2):** Discover and access the `bob` user profile (`/profile/187985`) via `/search` user enumeration and direct profile access (also reachable via login injection bypass on `/login`), extracting **Flag 2** from `bob`'s secret field.
- **Task 3 (Flag 3):** Test the **Search Users** feature (`/search`) with a boolean SQL injection payload (`admin' or 2 LIKE 2--`) to enumerate all hidden database records and extract **Flag 3**.
- **Task 4 (Flag 4):** Leverage the newly enumerated user ID (`576786` for `rooty`) to test `/profile/576786` for Insecure Direct Object Reference (IDOR) / missing access control and extract **Flag 4**.

![Lab Overview Completed](./images/15_lab_overview_completed.png)

---

## 🛠️ Tools Used

| Tool | Purpose in This Lab |
|---|---|
| **Mozilla Firefox** | Manual web browsing, URL navigation, and parameter testing |
| **Firefox View Page Source (`Ctrl+U`)** | Inspecting client-side HTML and JavaScript code for unsafe functions and comments |
| **Manual SQL Injection Payloads** | Testing boolean/tautology logic (`admin' or 2 LIKE 2--`) in input fields |

---

## 🌐 Target Information

| Parameter | Details |
|---|---|
| **Target Hostname** | `target.ine.local` |
| **Target URL** | `http://target.ine.local` |
| **Application Routes** | `/login`, `/search`, `/about-ctf?total_flags=4`, `/profile/<user_id>` |
| **Identified Weaknesses** | Unsafe `eval()` on URL parameter, Login/Search SQL Injection, Insecure Direct Object Reference (IDOR) on `/profile/<id>` |

---

## 🔍 Step-by-Step Walkthrough (In Exact Order)

### Step 1: Initial Application Reconnaissance (`/login`)

Begin by opening `http://target.ine.local/login` in Mozilla Firefox to map the visible application surface.

```text
http://target.ine.local/login
```

**Observations:**
- The landing page presents a **Log In** form accepting `Email` and `Password`.
- The top navigation bar links to three main sections:
  - **Home** (`/login`)
  - **Search User** (`/search`)
  - **About CTF** (`/about-ctf?total_flags=4`)

![Initial Login Page](./images/01_login_page.png)

---

### Step 2: Identifying the `About CTF` Endpoint & Query Parameter

Hovering over **About CTF** in the navigation bar reveals the target URL in the browser status bar:

```text
http://target.ine.local/about-ctf?total_flags=4
```

**Why this matters for exam testing:**
Whenever a URL includes an explicit query parameter like `?total_flags=4`, check how the application uses that parameter—both server-side and inside client-side JavaScript.

![About CTF Navigation Link](./images/02_about_ctf_link.png)

---

### Step 3: Opening Page Source on `/about-ctf?total_flags=4`

Navigate to `http://target.ine.local/about-ctf?total_flags=4`. The page displays:
`Total Flags to Capture: 4`.

Right-click on the page and select **View Page Source** (or press `Ctrl + U`) to inspect the underlying HTML and JavaScript logic for Task 1 (*"Identify a vulnerability in the 'About CTF' page — Look for a vulnerable function that may expose critical information"*).

![Viewing Page Source on About CTF](./images/03_about_ctf_view_source.png)

---

### Step 4: Analyzing the Vulnerable `eval()` Call (Flag 1)

Inspecting `view-source:http://target.ine.local/about-ctf?total_flags=4` reveals the client-side `<script>` block at the bottom of the document:

```html
<!-- JavaScript -->
<script>
    const urlParams = new URLSearchParams(window.location.search);
    const totalFlags = urlParams.get('total_flags') || 4;

    try {
        const result = eval(totalFlags); // FLAG1_d6b0d480d1e548f28ea35500535f441e
        document.getElementById('flags-result').innerText = `Total Flags to Capture: ${result}`;
    } catch (error) {
        document.getElementById('flags-result').innerText = `Error: Invalid flag number`;
    }
</script>
```

**Root Cause Analysis:**
- The application reads the `total_flags` query parameter directly from `window.location.search` and passes it straight into `eval(totalFlags)` without validation.
- Passing untrusted URL input to JavaScript's `eval()` allows **arbitrary JavaScript execution / DOM-based XSS** (e.g., `?total_flags=alert(document.domain)`).
- Directly on line 39 alongside `eval(totalFlags);`, a developer comment exposes **Flag 1**.

![View Source Exposing eval() and Flag 1](./images/04_about_ctf_eval_flag1.png)

✅ **Flag 1 Captured:** `FLAG1_d6b0d480d1e548f28ea35500535f441e`

---

### Step 5: Navigating to the `Search User` Feature

Return to `http://target.ine.local/login` and select **Search User** (`http://target.ine.local/search`) from the top navigation bar to investigate user lookup functionality.

![Navigating to Search User](./images/05_search_user_nav_link.png)

---

### Step 6: Testing Normal Search Behavior (`bob`)

On `http://target.ine.local/search`, test how the **Search Users** form responds to a standard username query by entering:

```text
bob
```

![Searching for Username bob](./images/06_search_user_bob.png)

---

### Step 7: Observing Search Output & User ID Format

Submitting `bob` returns a matching record formatted as `<user_id>: <username>`:

```text
• 187985: bob
```

**Why this output is critical:**
- The application exposes internal numeric user IDs alongside usernames (`187985` for `bob`).
- This immediately signals two things to test:
  1. Whether `/profile/<user_id>` can be accessed directly without authentication/authorization checks (**IDOR**).
  2. Whether the search query input is sanitized against **SQL Injection**.

![Search Output Revealing Bob's ID 187985](./images/07_search_user_bob_id.png)

---

### Step 8: Navigating Directly to `bob`'s Profile (`/profile/187985`)

Using the discovered user ID (`187985`), navigate directly to the profile endpoint in the Firefox address bar:

```text
http://target.ine.local/profile/187985
```

![Navigating to /profile/187985](./images/08_profile_bob_url.png)

---

### Step 9: Extracting Flag 2 from `bob`'s Profile Data

`http://target.ine.local/profile/187985` renders without blocking unauthenticated or unauthorized access, exposing `bob`'s full **Profile Data**:

```text
Username:  bob
Email:     bob@inestudent.com
Mobile:    6694567890
Address:   93 Main St, NY
Secret:    FLAG2_cd45d1e8ce314ebb8faf51f33bb7b79d
```

> **Exam Note (Task 2 Context):** Task 2 notes that the `/login` page also contains an authentication SQL injection flaw (e.g., testing `' OR 1=1 --` or `bob@inestudent.com'--` in the email field redirects into the logged-in user's profile at `/profile/187985`). Because `/profile/<id>` additionally lacks server-side session authorization checks, both login SQL injection and direct IDOR navigation to `/profile/187985` reveal **Flag 2**.

![Bob Profile Data Showing Flag 2](./images/09_profile_bob_flag2.png)

✅ **Flag 2 Captured:** `FLAG2_cd45d1e8ce314ebb8faf51f33bb7b79d`

---

### Step 10: Testing SQL Injection in **Search Users** (`/search`)

Next, address Task 3 (*"Exploit the search functionality to discover hidden users"*). Return to `http://target.ine.local/search` and test whether the search input is concatenated directly into a backend SQL query.

Enter the following SQL injection tautology payload into the **Search Users** box:

```sql
admin' or 2 LIKE 2--
```

**How this payload works:**
- `admin'`: Supplies a test value and closes the SQL single-quoted string literal (`'`).
- `or 2 LIKE 2`: Adds a boolean condition that always evaluates to `TRUE` (an alternative to `1=1` that avoids the `=` operator in case equality filters exist).
- `--`: SQL comment sequence instructing the database engine to ignore the rest of the original query (such as the closing quote or additional `AND` filters).

![Entering SQLi Payload in Search Users](./images/10_search_sqli_payload.png)

---

### Step 11: Dumping All Hidden Users & Capturing Flag 3

Submitting `admin' or 2 LIKE 2--` causes the backend query's `WHERE` clause to evaluate to `TRUE` for every row in the database table, enumerating all stored users and revealing **Flag 3**:

```text
• 187985: bob
• 243344: alice
• 354679: charlie
• 576786: rooty
• 868871: admin
• 996783: FLAG3_9b005d4527d545a6aff0119b24bb4ac8
```

![SQL Injection Output Revealing Hidden Users and Flag 3](./images/11_search_sqli_dump_flag3.png)

✅ **Flag 3 Captured:** `FLAG3_9b005d4527d545a6aff0119b24bb4ac8`

---

### Step 12: Selecting High-Value Enumerated Account (`rooty` — `576786`)

From the enumerated list of hidden accounts, note the remaining user IDs:
- `243344` (`alice`)
- `354679` (`charlie`)
- `576786` (`rooty`)
- `868871` (`admin`)

Select ID **`576786`** (`rooty`) to inspect its profile page for Task 4 (*"Leverage user profile enumeration to extract sensitive data"*).

![Selecting User ID 576786 (rooty)](./images/12_select_rooty_id.png)

---

### Step 13: Exploiting IDOR on `/profile/576786`

Construct the profile URL using `rooty`'s user ID (`576786`) and navigate to it in Firefox:

```text
http://target.ine.local/profile/576786
```

![Navigating to /profile/576786](./images/13_profile_rooty_url.png)

---

### Step 14: Capturing Flag 4 from `rooty`'s Profile

The server returns `rooty`'s **Profile Data** without verifying whether the requester is authenticated as `rooty`, exposing **Flag 4** in the `Secret` field:

```text
Username:  rooty
Email:     rooty@inestudent.com
Mobile:    1234567890
Address:   Root Lane, NY
Secret:    FLAG4_97c19e66ebc149969949da7548d103dd
```

![Rooty Profile Data Showing Flag 4](./images/14_profile_rooty_flag4.png)

✅ **Flag 4 Captured:** `FLAG4_97c19e66ebc149969949da7548d103dd`

---

## 🏁 Flags / Objectives Summary

| Flag # | Lab Objective | Vulnerability / Technique | Location / Payload | Flag Value |
|:---:|---|---|---|---|
| **Flag 1** | Identify vulnerability in the 'About CTF' page | Unsafe `eval(totalFlags)` & source comment disclosure | `view-source:http://target.ine.local/about-ctf?total_flags=4` | `FLAG1_d6b0d480d1e548f28ea35500535f441e` |
| **Flag 2** | Access `bob` profile data / login bypass target | `/profile/187985` access (IDOR / `/login` SQLi target) | `http://target.ine.local/profile/187985` | `FLAG2_cd45d1e8ce314ebb8faf51f33bb7b79d` |
| **Flag 3** | Enumerate hidden users via search functionality | SQL Injection tautology using `LIKE` (`' or 2 LIKE 2--`) | `/search` → `admin' or 2 LIKE 2--` | `FLAG3_9b005d4527d545a6aff0119b24bb4ac8` |
| **Flag 4** | Extract sensitive data via profile enumeration | Insecure Direct Object Reference (IDOR) | `http://target.ine.local/profile/576786` | `FLAG4_97c19e66ebc149969949da7548d103dd` |

---

## 🧠 Key Learnings & eCPPT Exam Takeaways

1. **Always Read Client-Side Source Code (`Ctrl + U`):**
   - Look for dangerous JavaScript sinks like `eval()`, `innerHTML`, or `document.write()` paired with `URLSearchParams` or `location.search`.
   - Always check comments inside `<script>` tags and HTML templates—sensitive tokens and debug notes often remain in production builds.

2. **Alternative SQL Injection Tautologies:**
   - When standard payloads like `' OR 1=1--` are blocked or tested against simple WAF/regex filters, keep alternative boolean expressions ready—such as `' or 2 LIKE 2--`, `' OR 'a'='a'--`, or `' OR 1 IS NOT NULL--`.

3. **Chaining Enumeration with IDOR:**
   - Anytime a search or API endpoint leaks internal record IDs (`187985: bob`, `576786: rooty`), immediately test whether profile/object endpoints (`/profile/<id>`) enforce ownership checks.
   - Even non-sequential 6-digit IDs do not protect against IDOR when another endpoint leaks them.

4. **Remediation Best Practices:**
   - **Avoid `eval()`:** Parse numeric parameters safely using `Number()` / `parseInt()` and validate types explicitly.
   - **Prevent SQL Injection:** Use parameterized queries (prepared statements) for both login and search queries.
   - **Prevent IDOR:** Validate the authenticated user's session server-side on every `/profile/<id>` request (e.g., verify `session.user_id == requested_id` or derive the profile strictly from the server-side session rather than a URL parameter).
