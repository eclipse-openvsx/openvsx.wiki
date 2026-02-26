## Extension Scanning

Open VSX registries can scan extensions at publish time. If scanning is enabled on the registry you are publishing to, your extension is automatically checked before it becomes available.

There are three possible checks:

1. **Secret Detection** — Looks for leaked credentials, API keys, and tokens in your files.
2. **Blocklist Check** — Compares file hashes against a list of known-bad files.
3. **Namespace Similarity** — Blocks names that are too similar to existing extensions (typosquatting protection).

Each check is configured by the registry operator. Some may be enabled in "monitor-only" mode (findings are recorded but publishing proceeds), while others may block publishing outright.

---

### What Happens During Publishing

When you run `ovsx publish`, the server:

1. Receives and extracts your `.vsix` archive.
2. Runs all enabled checks against the contents.
3. If a check finds an issue and is enforced, publishing is **rejected** with an error message.
4. If all checks pass (or none are enforced), the extension is published normally.

The error message from a rejected publish will tell you which check failed and why.

---

### Secret Detection

This check scans your extension's files for patterns that look like leaked secrets — API keys, tokens, passwords, private keys, etc.

**Common reasons for rejection:**

- Hardcoded API keys or tokens in source files.
- Private keys or credentials accidentally bundled in the `.vsix`.
- Test credentials that match secret patterns.

**How to fix it:**

- Remove the secret from your code. Use environment variables or config files instead.
- If it's a false positive (e.g., a test value that looks like a key), add a suppression comment on the same line. The registry operator configures which markers are recognized. A common one is:

```javascript
const TEST_KEY = "not-a-real-key-just-for-tests"; // secret-detector:ignore
```


---

### Blocklist Check

This check compares SHA256 hashes of files inside your extension against a list of known-bad files maintained by the registry operator.

**Common reasons for rejection:**

- Your extension contains a file that was previously identified as malicious or policy-violating.

**How to fix it:**

- If you believe the block is a mistake, contact the registry operator.

---

### Namespace Similarity

This check prevents typosquatting by comparing your extension and namespace names against existing ones. If your name is too similar to an existing extension, publishing is blocked.

**Common reasons for rejection:**

- Extension name is very close to a popular existing extension (e.g., `vscod-python` vs `vscode-python`).
- Namespace name is nearly identical to a well-known publisher.

**How to fix it:**

- Choose a more distinct name for your extension or namespace.
- If you are the legitimate owner of both the new and existing names, contact the registry operator. Verified publishers and namespace members may be exempt from this check depending on the registry's configuration.

---

### Tips for Publishers

- **Check your `.vsix` contents before publishing.** Run `vsce package` and inspect what gets bundled. Use a `.vscodeignore` file to exclude test credentials, build artifacts, and unnecessary files.
- **Use environment variables for secrets.** Never hardcode API keys, tokens, or passwords in source code that ships in your extension.
- **Use distinct names.** Pick extension and namespace names that clearly differentiate your work from existing extensions.
- **Read the error message.** When publishing is rejected, the error message tells you exactly which check failed and what was found. Fix the specific issue and try again.