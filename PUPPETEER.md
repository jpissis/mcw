# Puppeteer MCP Server

A Model Context Protocol (MCP) server that enables Claude Code to interact with web browsers through Puppeteer. This integration allows automated browser testing, web scraping, screenshot capture, form filling, and dynamic web page interaction directly from your Claude conversations.

## What is Puppeteer?

Puppeteer is a Node.js library that provides a high-level API to control Chrome or Chromium browsers. When integrated with Claude Code through MCP, it enables:

- **Browser Automation**: Navigate, click, type, and interact with web pages
- **Testing**: Validate UI behavior and user flows
- **Screenshots**: Capture visual snapshots of pages or specific elements
- **Form Filling**: Automate data entry and submission
- **Web Scraping**: Extract structured data from websites
- **Performance Analysis**: Measure page load times and network activity

## Prerequisites

**Node.js Version:**
- Node.js 18.0.0 or higher required
- Recommended: Node.js 20+ for best compatibility
- Check your version: `node --version`

**Why Node 18+?**
The Puppeteer MCP server uses modern JavaScript features and ES modules that require Node 18 or later.

## Installation

The Puppeteer MCP server is automatically installed when invoked through `npx`. No manual installation is required.

### 1. Configure MCP Server

The `.mcp.json` file in your project root should include the Puppeteer server configuration:

```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-puppeteer"]
    }
  }
}
```

**Configuration Breakdown:**
- **`command: "npx"`**: Uses npx to run the package without global installation
- **`args: ["-y", "@modelcontextprotocol/server-puppeteer"]`**:
  - `-y` flag automatically confirms package installation
  - `@modelcontextprotocol/server-puppeteer` is the official MCP server package

### 2. Enable in Claude Code

Create or edit `.claude/settings.local.json` in your project:

```json
{
  "enabledMcpjsonServers": [
    "puppeteer"
  ],
  "enableAllProjectMcpServers": true
}
```

### 3. Verify Connection

Restart Claude Code and verify the Puppeteer server is connected by asking:

```
"Can you navigate to example.com and take a screenshot?"
```

If successful, Claude will open a browser, navigate to the page, and capture a screenshot.

## Core Capabilities

### 1. Browser Navigation

Navigate to any URL and interact with the loaded page.

**Available Actions:**
- Navigate to URL
- Go back/forward in browser history
- Reload pages
- Wait for specific elements or content

**Example Usage:**
```
"Navigate to https://github.com and take a screenshot"
"Go to the login page at example.com/login"
```

**Under the Hood:**
```javascript
// Claude uses these Puppeteer MCP tools:
- puppeteer_navigate({ url: "https://example.com" })
- puppeteer_navigate_back()
```

### 2. Screenshots

Capture visual snapshots of entire pages or specific elements.

**Screenshot Options:**
- Full page screenshots (including scrollable content)
- Viewport screenshots (visible area only)
- Element-specific screenshots
- PNG or JPEG format
- Custom dimensions

**Example Usage:**
```
"Take a screenshot of the entire homepage"
"Screenshot the navigation header only"
"Capture the login form at 1920x1080 resolution"
```

**Configuration:**
```javascript
// Screenshot parameters
{
  name: "page-screenshot",
  type: "png",           // or "jpeg"
  fullPage: true,        // captures entire scrollable page
  selector: "#header"    // optional: screenshot specific element
}
```

**Saved Location:**
Screenshots are saved in your current working directory with timestamp-based naming: `page-{timestamp}.png`

### 3. Form Interaction

Fill out forms, submit data, and interact with input fields.

**Supported Input Types:**
- Text inputs
- Textareas
- Select dropdowns
- Checkboxes
- Radio buttons
- File uploads

**Example Usage:**
```
"Fill out the contact form with name: John Doe, email: john@example.com"
"Select 'Premium' from the subscription dropdown"
"Upload the file test-data.csv to the file input"
```

**Under the Hood:**
```javascript
// Multi-field form filling
puppeteer_fill_form({
  fields: [
    { name: "email field", type: "textbox", ref: "#email", value: "user@example.com" },
    { name: "subscribe checkbox", type: "checkbox", ref: "#subscribe", value: "true" }
  ]
})
```

### 4. Element Interaction

Click, hover, drag, and interact with page elements.

**Available Actions:**
- Click (left, right, middle, double-click)
- Hover
- Drag and drop
- Key presses
- Element evaluation (run JavaScript on elements)

**Example Usage:**
```
"Click the 'Submit' button"
"Hover over the navigation menu"
"Drag the first item to the second position"
"Press Enter to submit the form"
```

**Advanced Interaction:**
```javascript
// Click with modifiers
puppeteer_click({
  element: "Submit button",
  ref: "#submit-btn",
  button: "left",
  modifiers: ["Control"]  // Ctrl+Click
})
```

### 5. Content Extraction

Extract data from web pages using snapshots or JavaScript evaluation.

**Methods:**
- Accessibility snapshots (structured page content)
- JavaScript evaluation (custom data extraction)
- Console message monitoring
- Network request inspection

**Example Usage:**
```
"What are all the product names on this page?"
"Extract all email addresses from the contact page"
"Get the page title and meta description"
```

**JavaScript Evaluation:**
```javascript
// Run custom JavaScript in page context
puppeteer_evaluate({
  function: "() => { return document.title }"
})

// With element reference
puppeteer_evaluate({
  function: "(element) => { return element.innerText }",
  args: [{ uid: "element-ref" }]
})
```

### 6. Browser State Management

Manage browser windows, tabs, and page state.

**Capabilities:**
- Multiple tabs management
- Browser window resizing
- Page snapshots
- Console monitoring
- Network request tracking

**Example Usage:**
```
"Open a new tab and navigate to example.com"
"Resize the browser to mobile dimensions (375x667)"
"Show me all console errors on this page"
"List all network requests made by the page"
```

## Practical Usage Examples

### Example 1: E2E Testing a Login Flow

```
"Test the login flow at https://app.example.com:
1. Navigate to the login page
2. Fill in email: test@example.com
3. Fill in password: testpass123
4. Click the login button
5. Verify we reached the dashboard
6. Take a screenshot of the result"
```

**What Claude Does:**
1. Opens browser and navigates to URL
2. Takes snapshot to identify form elements
3. Fills email and password fields
4. Clicks login button
5. Waits for navigation
6. Captures screenshot for verification

### Example 2: Web Scraping Product Data

```
"Go to https://example-shop.com/products and extract:
- Product names
- Prices
- Availability status
Save the data as a structured list"
```

**What Claude Does:**
1. Navigates to products page
2. Takes accessibility snapshot
3. Evaluates JavaScript to extract data
4. Structures results in readable format

### Example 3: Visual Regression Testing

```
"Take screenshots of the homepage at these breakpoints:
- Desktop: 1920x1080
- Tablet: 768x1024
- Mobile: 375x667
Save them with descriptive names"
```

**What Claude Does:**
1. Navigates to homepage
2. Resizes browser for each breakpoint
3. Captures full-page screenshot
4. Saves with naming convention: `homepage-{breakpoint}.png`

### Example 4: Form Validation Testing

```
"Test the signup form validation at /signup:
1. Submit empty form and check error messages
2. Submit with invalid email and check validation
3. Submit with valid data and verify success"
```

**What Claude Does:**
1. Navigates to signup page
2. Attempts submission without filling
3. Captures error states
4. Tests each validation scenario
5. Reports findings with screenshots

### Example 5: Performance Monitoring

```
"Load https://example.com and tell me:
- All network requests made
- Any console errors
- Page load time"
```

**What Claude Does:**
1. Enables network and console monitoring
2. Navigates to URL
3. Collects performance data
4. Lists all requests and errors
5. Reports metrics

## Debugging Techniques

### 1. Visual Debugging with Screenshots

**Problem:** Test fails but you don't know the page state.

**Solution:**
```
"Take screenshots at each step of the checkout process"
"Show me what the page looks like before and after clicking submit"
```

**Why It Helps:**
Visual confirmation reveals UI state, missing elements, or unexpected rendering.

### 2. Console Message Analysis

**Problem:** JavaScript errors might be breaking functionality.

**Solution:**
```
"Show me all console errors on the current page"
"List console messages including warnings"
```

**What You Get:**
```
Console Messages:
- [error] Uncaught TypeError: Cannot read property 'value' of null
- [warning] Feature X is deprecated
- [info] API call successful
```

### 3. Network Request Inspection

**Problem:** API calls failing or returning unexpected data.

**Solution:**
```
"Show me all network requests when I submit the form"
"List failed network requests on this page"
```

**What You Get:**
```
Network Requests:
- POST /api/login - Status: 401 - Failed
- GET /api/user - Status: 200 - Success
```

### 4. Element State Verification

**Problem:** Button not clickable or element not visible.

**Solution:**
```
"Take a snapshot and show me if the submit button is present"
"Evaluate if the element #login-btn is disabled"
```

**JavaScript Check:**
```
"Run this JavaScript and tell me the result:
document.querySelector('#login-btn').disabled"
```

### 5. Wait Strategies

**Problem:** Elements not loading in time.

**Solution:**
```
"Wait for the text 'Welcome back' to appear before proceeding"
"Wait 3 seconds for animations to complete"
```

**Available Wait Methods:**
- Wait for text to appear/disappear
- Wait for specific time
- Wait for navigation
- Wait for network idle

### 6. Multi-Tab Debugging

**Problem:** Testing popup windows or multi-tab flows.

**Solution:**
```
"Open a new tab, navigate to the OAuth callback URL"
"List all open tabs and their URLs"
"Switch to the second tab and take a screenshot"
```

**Tab Management:**
```javascript
// Claude uses these commands:
browser_tabs({ action: "list" })
browser_tabs({ action: "new" })
browser_tabs({ action: "select", index: 1 })
```

## Advanced Patterns

### Custom JavaScript Execution

Run any JavaScript in the browser context:

```
"Execute this JavaScript and return the result:
Array.from(document.querySelectorAll('.product'))
  .map(el => ({
    name: el.querySelector('.name').textContent,
    price: el.querySelector('.price').textContent
  }))"
```

### Conditional Logic

```
"If the page title contains 'Error', take a screenshot and show me console logs"
"Only click the accept button if the cookie banner is visible"
```

### Data-Driven Testing

```
"Test login with these credentials:
- user1@example.com / pass123
- user2@example.com / pass456
- invalid@example.com / wrong
Report which ones succeed"
```

### Browser Emulation

```
"Resize the browser to iPhone 12 dimensions and test the mobile menu"
"Navigate to the site with network throttling set to Slow 3G"
```

## Common Issues and Solutions

### Issue 1: Browser Not Launching

**Symptoms:**
```
Error: Could not connect to browser
```

**Solutions:**
1. Verify Node.js version: `node --version` (must be 18+)
2. Clear npx cache: `npx clear-npx-cache`
3. Manually install: `npm install -g @modelcontextprotocol/server-puppeteer`
4. Check for conflicting Chrome processes

### Issue 2: Element Not Found

**Symptoms:**
```
Error: Element not found: #submit-btn
```

**Solutions:**
1. Take a snapshot first: "Show me the page structure"
2. Wait for element to load: "Wait for the submit button to appear"
3. Use accessibility tree reference from snapshot
4. Check if element is in iframe or shadow DOM

### Issue 3: Screenshot Timing Issues

**Symptoms:**
Screenshot shows loading state or incomplete content.

**Solutions:**
```
"Wait for the page to fully load before taking screenshot"
"Wait for text 'Content loaded' to appear, then screenshot"
"Wait 2 seconds for animations, then capture"
```

### Issue 4: Form Submission Not Working

**Symptoms:**
Form fills but doesn't submit.

**Solutions:**
1. Explicitly click submit: "Click the submit button after filling"
2. Use Enter key: "Press Enter to submit the form"
3. Wait for validation: "Wait 1 second after filling before submit"
4. Check for JavaScript validation errors

### Issue 5: Network Request Failures

**Symptoms:**
API calls return 401/403 or CORS errors.

**Solutions:**
1. Check if authentication is needed
2. Verify CORS headers in network logs
3. Test with proper credentials
4. Use browser's cookie/session state

## Best Practices

### 1. Always Take Snapshots First

Before interacting with elements, take a snapshot to identify correct selectors:

```
"Take a snapshot of the login page"
[Snapshot shows element references]
"Now fill the email field shown as uid: abc123"
```

### 2. Use Descriptive Element Names

Help Claude identify elements with clear descriptions:

```
✅ Good: "Click the blue 'Sign Up' button in the header"
❌ Poor: "Click the button"
```

### 3. Wait for Dynamic Content

Always wait for dynamic content to load:

```
"Navigate to dashboard, wait for 'Welcome' text, then screenshot"
```

### 4. Verify Each Step

For critical flows, verify success at each step:

```
"1. Fill login form
2. Verify fields are filled correctly
3. Click submit
4. Wait for redirect
5. Verify we're on dashboard
6. Take screenshot proof"
```

### 5. Handle Errors Gracefully

Plan for failure scenarios:

```
"Try to login, but if you see an error message,
take a screenshot and show me the error text"
```

### 6. Clean Up After Tests

Close tabs and reset state:

```
"After testing, close all extra tabs and navigate back to homepage"
```

### 7. Use Relative Selectors

When possible, use semantic selectors that survive refactors:

```
✅ Good: "Click the button with text 'Submit'"
❌ Poor: "Click element at coordinates 500, 300"
```

## Security Considerations

### 1. Credentials Management

**Never hardcode credentials in conversations:**

❌ **Don't:**
```
"Login with username: admin@company.com, password: Secret123!"
```

✅ **Do:**
```
"Login with the test credentials from the .env file"
"Use the credentials I provided earlier in this session"
```

### 2. Sensitive Data

**Avoid capturing sensitive information:**

```
"Take a screenshot but blur out any credit card numbers"
"Extract user data but exclude email addresses and phone numbers"
```

### 3. Testing in Production

**Always use staging/test environments:**

```
✅ "Test the checkout flow on staging.example.com"
❌ "Test the checkout flow on www.example.com"
```

### 4. Rate Limiting

**Respect server rate limits:**

```
"Test the search feature but wait 2 seconds between queries"
```

## Integration with Other MCP Servers

### Puppeteer + Planka

Automate testing and create tasks for bugs:

```
"Test the login flow. If it fails, create a Planka card with:
- Screenshot of the failure
- Console errors
- Network requests that failed"
```

### Puppeteer + GitLab

Link testing to CI/CD:

```
"Run the checkout test and post results as a comment on
GitLab merge request #123"
```

### Puppeteer + Chrome DevTools

Use both for comprehensive testing:

```
"Use Puppeteer for initial navigation, then switch to
Chrome DevTools for performance profiling"
```

## Comparison: Puppeteer vs Chrome DevTools MCP

Both servers enable browser automation, but serve different purposes:

| Feature | Puppeteer MCP | Chrome DevTools MCP |
|---------|---------------|---------------------|
| **Use Case** | Headless automation, testing | Interactive debugging |
| **Browser Control** | Launches own instances | Connects to existing browser |
| **Performance** | Faster for automated tasks | Better for manual inspection |
| **Debugging** | Screenshot-based | Real-time DevTools access |
| **Network Throttling** | Limited | Full DevTools features |
| **Best For** | CI/CD, testing, scraping | Live debugging, performance analysis |

**When to Use Puppeteer:**
- Automated testing in CI/CD
- Web scraping
- Screenshot generation
- Headless browser tasks

**When to Use Chrome DevTools:**
- Interactive debugging
- Performance profiling
- Network inspection
- Element inspection

## Resources

**Official Documentation:**
- Puppeteer Docs: https://pptr.dev/
- MCP Protocol: https://modelcontextprotocol.io/
- Puppeteer MCP Server: https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer

**Learning Resources:**
- Puppeteer API Reference: https://pptr.dev/api
- Browser Automation Patterns: https://pptr.dev/guides
- Testing Best Practices: https://pptr.dev/guides/testing

**Community:**
- Puppeteer GitHub Issues: https://github.com/puppeteer/puppeteer/issues
- MCP Discord: https://discord.gg/modelcontextprotocol

## Troubleshooting Checklist

Before reporting issues, verify:

- [ ] Node.js version 18+ installed
- [ ] `.mcp.json` contains puppeteer configuration
- [ ] Puppeteer enabled in `.claude/settings.local.json`
- [ ] Claude Code restarted after configuration changes
- [ ] No firewall blocking Chrome/Chromium downloads
- [ ] Sufficient disk space for browser installation
- [ ] Not running too many browser instances simultaneously

## Summary

Puppeteer MCP integration brings powerful browser automation to Claude Code. Use it for:

✅ **Testing**: Automated E2E tests and regression testing
✅ **Debugging**: Visual verification with screenshots
✅ **Data Extraction**: Web scraping and content analysis
✅ **Validation**: Form testing and user flow verification
✅ **Performance**: Network monitoring and console logging

Start with simple navigation and screenshots, then progress to complex multi-step automation as you become comfortable with the capabilities.
