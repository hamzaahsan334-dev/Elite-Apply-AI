# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## Reporting a Vulnerability

We take the security of EliteApply AI seriously. If you believe you have found a security vulnerability, please report it to us as described below.

### Reporting Process

1. **DO NOT** open a public GitHub issue for security vulnerabilities
2. Email us at [security@eliteapply.ai](mailto:security@eliteapply.ai) with:
   - Description of the vulnerability
   - Steps to reproduce the issue
   - Potential impact assessment
   - Any suggested fixes (if you have them)

### What to Expect

- **Acknowledgment**: Within 48 hours of receiving your report
- **Investigation**: We will investigate and validate the issue within 5 business days
- **Resolution**: Depending on severity:
  - **Critical**: Patch released within 7 days
  - **High**: Patch released within 14 days
  - **Medium/Low**: Patch released in next scheduled update
- **Credit**: We will publicly credit reporters (unless you prefer to remain anonymous)

### Security Best Practices for Users

#### API Keys and Credentials
- **NEVER** commit `.env` files or API keys to version control
- Use environment variables or secure secret management
- Rotate API keys regularly
- The `.env.example` file is provided as a template - copy it to `.env` and fill in your credentials

#### Browser Security
- EliteApply connects to your local Chrome instance via CDP (Chrome DevTools Protocol)
- Only run this tool on trusted networks
- The `--remote-debugging-port=9222` flag should only be enabled when actively using the tool
- Close Chrome's remote debugging session when not in use

#### LLM API Usage
- Monitor your OpenAI API usage regularly
- Set spending limits in your OpenAI account
- Use separate API keys for development and production
- Consider using LiteLLM proxy for API key management

#### Data Privacy
- User preferences file contains personal information - store securely
- Application data processed by EliteApply is not stored permanently (stateless operation)
- Be cautious when running on shared computers
- Clear browser history and cache after use if concerned about privacy

### Known Security Measures

This project implements:
- ✅ No hardcoded credentials in source code
- ✅ Environment variable-based configuration
- ✅ Pydantic validation for input sanitization
- ✅ Structured logging without sensitive data exposure
- ✅ Anti-detection measures for browser automation

### Security Roadmap

Planned security improvements:
- [ ] Encrypted storage for user preferences
- [ ] API key rotation automation
- [ ] Rate limiting for LLM API calls
- [ ] Audit logging for all browser interactions
- [ ] Sandboxed browser context for untrusted websites

## Vulnerability Disclosure Policy

We follow a coordinated disclosure process:
1. Reporter submits vulnerability details
2. Our team validates and assesses the issue
3. We develop and test a fix
4. Fix is released to supported versions
5. Public disclosure after users have had time to update

## Contact

- Security Issues: [security@eliteapply.ai](mailto:security@eliteapply.ai)
- General Questions: [research@eliteapply.ai](mailto:research@eliteapply.ai)
- Emergency: Use email with [URGENT SECURITY] in subject line

---

**Thank you for helping keep EliteApply AI secure! 🙏**
