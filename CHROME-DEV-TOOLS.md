# Chrome DevTools MCP Server

## Overview

The Chrome DevTools MCP (Model Context Protocol) server enables Claude to interact directly with Google Chrome browser instances for debugging, testing, automation, and web inspection tasks. This integration allows Claude to control Chrome programmatically, inspect web pages, debug applications, and automate browser workflows.

**Official Repository**: [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

---

## Prerequisites

### System Requirements

**⚠️ IMPORTANT: Node.js 20+ Required**

This MCP server requires **Node.js version 20 or higher** to function properly. Verify your Node.js version before installation:

```bash
node --version
```

If you need to upgrade Node.js:
- **Using nvm** (recommended):
  ```bash
  nvm install 20
  nvm use 20
  ```
- **Direct download**: Visit [nodejs.org](https://nodejs.org/) and install the LTS version

### Additional Requirements

- Google Chrome or Chromium browser installed
- Active internet connection for initial package installation
- Claude Code CLI or compatible MCP client

---

## Installation

### Step 1: Configure MCP Server

The Chrome DevTools MCP server is configured in your `.mcp.json` file. This configuration tells Claude Code how to launch and communicate with the Chrome DevTools server.

Add the following configuration to your `.mcp.json`:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

**Configuration Breakdown**:
- **`command`**: Uses `npx` to execute the package without global installation
- **`args`**:
  - `-y`: Auto-confirms package installation
  - `chrome-devtools-mcp@latest`: Ensures you always use the latest version

### Step 2: Initialize the Server

When you first use Chrome DevTools commands with Claude Code, the server will automatically:

1. Download the `chrome-devtools-mcp` package via npx
2. Launch a Chrome browser instance in debug mode
3. Establish a connection between Claude and Chrome
4. Make browser control tools available to Claude

**No manual installation required** - the server bootstraps itself on first use.

### Step 3: Verify Installation

Start Claude Code and check that the Chrome DevTools server is available:

```bash
claude code
```

Within Claude, you can verify by asking:
```
Can you list the available Chrome DevTools tools?
```

You should see tools like `mcp__chrome-devtools__navigate_page`, `mcp__chrome-devtools__take_snapshot`, etc.

---

## How It Works

### Architecture

```
┌─────────────┐         MCP Protocol         ┌──────────────────────┐
│             │◄────────────────────────────►│  chrome-devtools-mcp │
│ Claude Code │                              │      (npx server)    │
│             │                              └──────────┬───────────┘
└─────────────┘                                         │
                                                        │ Chrome DevTools Protocol
                                                        │
                                               ┌────────▼─────────┐
                                               │  Chrome Browser  │
                                               │  (Debug Mode)    │
                                               └──────────────────┘
```

1. **Claude Code** communicates with the MCP server via the Model Context Protocol
2. **MCP Server** translates Claude's requests into Chrome DevTools Protocol commands
3. **Chrome Browser** executes the commands and returns results
4. **Responses** flow back through the chain to Claude for analysis

### Browser Control Mechanisms

The Chrome DevTools Protocol (CDP) provides programmatic access to:
- **DOM inspection and manipulation**
- **Network request monitoring**
- **Console message capture**
- **JavaScript execution in page context**
- **Screenshot and snapshot capabilities**
- **Performance profiling**
- **Browser navigation and page interaction**

---

## Usage Guide

### Basic Browser Operations

#### Navigate to a URL

```
Navigate to https://example.com and take a snapshot of the page
```

Claude will:
1. Open or navigate Chrome to the URL
2. Wait for page load
3. Capture an accessibility tree snapshot
4. Return structured page content for analysis

#### Take Screenshots

```
Take a screenshot of the current page and save it as homepage.png
```

Options available:
- **Full page**: Capture entire scrollable page
- **Viewport**: Capture visible area only
- **Element**: Capture specific element by selector

#### Inspect Page Elements

```
Take a snapshot of the page and show me all the navigation links
```

Claude can:
- Extract all interactive elements
- Identify buttons, links, forms
- Read text content and attributes
- Analyze page structure

### Advanced Interactions

#### Form Filling and Submission

```
Fill out the login form with username 'testuser' and password 'testpass123', then submit it
```

Claude will:
1. Locate form elements
2. Fill input fields
3. Click submit button
4. Monitor network requests
5. Report the result

#### Network Request Monitoring

```
Navigate to the dashboard page and show me all API requests made during page load
```

Capabilities:
- Capture all HTTP requests
- Filter by resource type (XHR, fetch, document, etc.)
- Inspect request/response headers
- View payload data
- Measure timing information

#### JavaScript Execution

```
Evaluate JavaScript to get the page title and all heading texts
```

Example evaluated script:
```javascript
() => {
  return {
    title: document.title,
    headings: Array.from(document.querySelectorAll('h1, h2, h3'))
      .map(h => h.textContent)
  }
}
```

#### Console Message Monitoring

```
Navigate to the app and show me any console errors or warnings
```

Claude can:
- Capture console logs (info, warn, error, debug)
- Monitor JavaScript errors
- Track console.log output
- Filter by severity level

### Performance Analysis

#### Core Web Vitals Measurement

```
Start a performance trace, reload the page, and analyze the Core Web Vitals
```

Metrics tracked:
- **LCP** (Largest Contentful Paint)
- **FID** (First Input Delay)
- **CLS** (Cumulative Layout Shift)
- **TTFB** (Time to First Byte)
- **FCP** (First Contentful Paint)

#### Performance Profiling

```
Record a performance trace while I navigate through the checkout flow
```

Claude will:
1. Start performance recording
2. Track page interactions
3. Measure render times
4. Identify performance bottlenecks
5. Generate insights and recommendations

---

## Practical Examples

### Example 1: Website Accessibility Audit

**Task**: Audit a website for accessibility issues

```
Navigate to https://mysite.com and perform an accessibility audit.
Check for:
- Missing alt text on images
- Proper heading hierarchy
- Form input labels
- Color contrast issues
```

**What Claude does**:
1. Navigates to the site
2. Takes accessibility tree snapshot
3. Analyzes semantic structure
4. Identifies missing ARIA labels
5. Reports findings with recommendations

### Example 2: Automated Testing

**Task**: Test a multi-step user flow

```
Test the signup flow:
1. Navigate to /signup
2. Fill in the registration form
3. Submit and verify redirect to dashboard
4. Check for welcome message
5. Report any console errors
```

**What Claude does**:
1. Executes each step programmatically
2. Validates state after each action
3. Captures screenshots at key points
4. Monitors network and console for errors
5. Provides pass/fail report

### Example 3: Content Extraction

**Task**: Extract structured data from a webpage

```
Navigate to the product listing page and extract:
- All product names
- Prices
- Availability status
- Product URLs
Format as a JSON array
```

**What Claude does**:
1. Loads the page
2. Inspects DOM structure
3. Executes JavaScript to extract data
4. Formats into requested structure
5. Returns clean JSON output

### Example 4: Performance Debugging

**Task**: Identify why a page loads slowly

```
Navigate to the slow-loading page, record performance, and identify:
- Largest blocking resources
- Long tasks
- Layout shift causes
- Render-blocking CSS/JS
```

**What Claude does**:
1. Starts performance trace
2. Loads page with instrumentation
3. Analyzes waterfall timeline
4. Identifies optimization opportunities
5. Provides actionable recommendations

### Example 5: Visual Regression Testing

**Task**: Compare page appearance across updates

```
Take screenshots of the homepage before and after deployment:
1. Navigate to staging.mysite.com
2. Take full-page screenshot as 'before.png'
3. Navigate to production.mysite.com
4. Take full-page screenshot as 'after.png'
```

Claude can then visually analyze differences or you can use external diff tools.

---

## Available Tools Reference

### Navigation & Page Control
- `navigate_page` - Navigate to URLs, go back/forward, reload
- `new_page` - Open new browser tab
- `close_page` - Close specific tab
- `select_page` - Switch between tabs
- `list_pages` - View all open tabs
- `resize_page` - Change viewport dimensions

### Content Inspection
- `take_snapshot` - Capture accessibility tree (text-based)
- `take_screenshot` - Capture visual screenshot (PNG/JPEG/WebP)
- `evaluate_script` - Execute JavaScript in page context

### Interaction
- `click` - Click elements
- `fill` - Type into input fields
- `fill_form` - Fill multiple fields at once
- `hover` - Hover over elements
- `drag` - Drag and drop elements
- `press_key` - Keyboard input
- `handle_dialog` - Accept/dismiss alerts and prompts
- `upload_file` - Upload files through file inputs

### Monitoring
- `list_network_requests` - View HTTP requests
- `get_network_request` - Inspect specific request details
- `list_console_messages` - View console logs
- `get_console_message` - Get specific console message

### Performance
- `performance_start_trace` - Begin performance recording
- `performance_stop_trace` - Stop and analyze recording
- `performance_analyze_insight` - Deep-dive into specific metrics

### Advanced
- `emulate` - Simulate network conditions, geolocation, CPU throttling
- `wait_for` - Wait for specific text to appear

---

## Best Practices

### 1. Always Take Snapshots Before Interactions

**Why**: Snapshots provide Claude with the current page structure, enabling accurate element targeting.

**Example**:
```
Take a snapshot, then click the 'Sign In' button
```

### 2. Use Specific Selectors

**Why**: Precise selectors reduce ambiguity and errors.

**Good**:
```
Click the button with uid='login-submit-btn'
```

**Avoid**:
```
Click a button somewhere
```

### 3. Monitor Network for Dynamic Content

**Why**: Many modern sites load data asynchronously.

**Example**:
```
Navigate to the dashboard, wait for the API request to /api/user/profile to complete,
then take a snapshot
```

### 4. Handle Dialogs Proactively

**Why**: Unhandled alerts can block automation.

**Example**:
```
Click the delete button, then handle the confirmation dialog by accepting it
```

### 5. Save Performance Traces for Analysis

**Why**: Trace files can be opened in Chrome DevTools for detailed inspection.

**Example**:
```
Start a performance trace and save it to trace.json.gz, reload the page,
then stop the trace
```

### 6. Use Accessibility Snapshots Over Screenshots

**Why**: Text-based snapshots are faster, more precise, and better for automation.

**When to use screenshots**:
- Visual verification needed
- Layout/design review
- Creating documentation

**When to use snapshots**:
- Element interaction
- Content extraction
- Automation tasks

---

## Troubleshooting

### Issue: "Node version 20+ required"

**Solution**:
```bash
# Check current version
node --version

# Upgrade with nvm
nvm install 20
nvm use 20

# Or download from nodejs.org
```

### Issue: Chrome won't launch

**Possible causes**:
1. Chrome not installed or not in PATH
2. Existing Chrome instances interfering
3. Insufficient permissions

**Solutions**:
```bash
# Ensure Chrome is installed
google-chrome --version  # Linux
chrome --version         # macOS
chrome.exe --version     # Windows

# Close all Chrome instances and retry
killall chrome           # macOS/Linux
taskkill /F /IM chrome.exe  # Windows
```

### Issue: "Cannot connect to browser"

**Solution**:
1. Restart Claude Code
2. Close all Chrome instances manually
3. Check firewall settings (ensure localhost connections allowed)
4. Verify Node.js version is 20+

### Issue: Elements not found

**Possible causes**:
- Page not fully loaded
- Dynamic content not yet rendered
- Incorrect element reference

**Solutions**:
```
# Wait for specific content
Navigate to the page and wait for text "Dashboard" to appear

# Take fresh snapshot before interaction
Take a new snapshot, then click the button with uid='xyz'

# Increase timeout for slow pages
Navigate to the page with a 30-second timeout
```

### Issue: Performance trace fails

**Solution**:
- Ensure sufficient disk space for trace files
- Use compressed format (.json.gz) for large traces
- Stop any existing traces before starting new ones

### Issue: npx downloads package every time

**Why**: Using `@latest` ensures updates but requires network checks

**Solution** (if you want to cache):
```bash
# Install globally instead
npm install -g chrome-devtools-mcp

# Update .mcp.json to use global installation
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "chrome-devtools-mcp"
    }
  }
}
```

---

## Security Considerations

### Browser Isolation

The Chrome instance launched by this MCP server runs in debug mode, which:
- ✅ Allows programmatic control
- ⚠️ Disables some security features
- ⚠️ Should not be used for sensitive browsing

**Recommendation**: Only use for development, testing, and automation tasks. Do not browse sensitive sites or enter real credentials unless specifically testing authentication flows.

### Credential Management

When testing authentication:
- Use test accounts, not production credentials
- Store credentials in environment variables, not code
- Clear cookies/storage after testing
- Use incognito/private mode when possible

### Network Security

- MCP server runs locally (localhost only)
- No external connections except user-initiated navigation
- Network monitoring does not intercept encrypted payloads (respects TLS)

---

## Advanced Configuration

### Custom Chrome Path

If Chrome is installed in a non-standard location:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"],
      "env": {
        "CHROME_PATH": "/path/to/custom/chrome"
      }
    }
  }
}
```

### Headless Mode

For automation without visible browser window:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"],
      "env": {
        "HEADLESS": "true"
      }
    }
  }
}
```

**Note**: Check the [official repository](https://github.com/ChromeDevTools/chrome-devtools-mcp) for the latest configuration options, as environment variables may vary by version.

---

## Learning Resources

### Understanding Chrome DevTools Protocol

- **Official CDP Documentation**: [chromedevtools.github.io/devtools-protocol](https://chromedevtools.github.io/devtools-protocol/)
- **Puppeteer Guides**: Similar automation tool using CDP
- **Chrome DevTools Documentation**: [developer.chrome.com/docs/devtools](https://developer.chrome.com/docs/devtools/)

### MCP Protocol

- **MCP Specification**: [modelcontextprotocol.io](https://modelcontextprotocol.io/)
- **Building MCP Servers**: Learn to create custom integrations
- **Anthropic MCP Documentation**: Official guides and examples

### Web Testing & Automation

- **Web Performance**: Learn about Core Web Vitals and optimization
- **Accessibility Testing**: WCAG guidelines and automated checks
- **Browser Automation Patterns**: Best practices for reliable testing

---

## Comparison with Other Tools

### Chrome DevTools MCP vs. Puppeteer MCP

| Feature | Chrome DevTools MCP | Puppeteer MCP |
|---------|---------------------|---------------|
| **Installation** | npx, auto-bootstrap | npx, auto-bootstrap |
| **Browser Control** | Full CDP access | High-level Puppeteer API |
| **Performance Tools** | Native CDP profiling | Limited |
| **Ease of Use** | Lower-level, more control | Higher-level, simpler API |
| **Best For** | Debugging, performance analysis | General automation, testing |

**When to use Chrome DevTools MCP**:
- Performance profiling and analysis
- Deep browser debugging
- Console and network inspection
- CDP-specific features

**When to use Puppeteer MCP**:
- Simple automation tasks
- Screenshot capture
- Form filling
- General web scraping

### Chrome DevTools MCP vs. Manual DevTools

| Aspect | MCP Server | Manual DevTools |
|--------|------------|-----------------|
| **Automation** | Fully automated | Manual interaction |
| **Reproducibility** | Perfect (scriptable) | Variable |
| **Speed** | Fast (programmatic) | Slower (human) |
| **Learning Curve** | Claude abstracts complexity | Direct tool knowledge |
| **Use Case** | CI/CD, bulk testing, automation | Development, debugging |

---

## Frequently Asked Questions

### Q: Do I need to install Chrome DevTools separately?

**A**: No. Chrome DevTools are built into the Chrome browser. This MCP server communicates with Chrome's built-in debugging interface.

### Q: Can I use this with other Chromium-based browsers?

**A**: Potentially yes (Brave, Edge, Vivaldi), but Chrome is officially supported. Set `CHROME_PATH` to point to your browser executable.

### Q: Does this work on all operating systems?

**A**: Yes - Chrome DevTools MCP supports Windows, macOS, and Linux, as long as Node.js 20+ and Chrome are installed.

### Q: Can I run multiple Chrome instances simultaneously?

**A**: Yes, using tabs (`new_page`, `select_page`). For completely separate instances, you'd need multiple MCP server configurations.

### Q: Will this interfere with my regular Chrome browsing?

**A**: No. The MCP server launches a separate Chrome instance in debug mode, isolated from your normal browsing profile.

### Q: Can I use browser extensions with this?

**A**: By default, the debug Chrome instance runs without extensions. You can configure a custom profile path to include extensions, but this is advanced usage.

### Q: How do I update to the latest version?

**A**: Using `@latest` in your configuration automatically pulls updates. To force a refresh:
```bash
npx clear-npx-cache
# Or
rm -rf ~/.npm/_npx
```

### Q: Is this free to use?

**A**: Yes, the Chrome DevTools MCP server is open source. Check the [repository license](https://github.com/ChromeDevTools/chrome-devtools-mcp) for details.

---

## Contributing & Support

### Get Help

- **GitHub Issues**: [Report bugs or request features](https://github.com/ChromeDevTools/chrome-devtools-mcp/issues)
- **Discussions**: Ask questions and share use cases
- **MCP Community**: Join the broader MCP ecosystem discussions

### Contributing

Contributions to the Chrome DevTools MCP server are welcome:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

See the [CONTRIBUTING.md](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/CONTRIBUTING.md) in the official repository for guidelines.

---

## Changelog & Updates

To stay informed about new features and changes:

- **Watch the GitHub repository**: Get notifications of releases
- **Check the releases page**: [github.com/ChromeDevTools/chrome-devtools-mcp/releases](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases)
- **Read release notes**: Understand breaking changes and new capabilities

---

## Summary

The Chrome DevTools MCP server transforms Chrome browser into a powerful automation and analysis tool accessible through Claude. Whether you're debugging web applications, testing user flows, analyzing performance, or extracting data, this integration provides programmatic access to Chrome's full debugging capabilities.

**Key Takeaways**:
1. ✅ Requires Node.js 20+
2. ✅ Zero-install via npx (auto-bootstraps)
3. ✅ Full Chrome DevTools Protocol access
4. ✅ Perfect for automation, testing, and performance analysis
5. ✅ Works alongside other MCP servers in Claude Code

Start by adding the configuration to your `.mcp.json`, then ask Claude to navigate to a webpage and explore what's possible.

**Next Steps**:
- Try the basic examples above
- Explore the available tools
- Integrate into your development workflow
- Share your use cases and learnings

---

**Documentation Version**: 1.0
**Last Updated**: 2025-01-25
**Official Repository**: [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
