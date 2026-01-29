# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## Security Considerations

### Current Security Model

Anonymous Chat is designed for casual, non-sensitive conversations. Please be aware:

- ✅ **Random Chat IDs**: Chat rooms use randomly generated IDs that are difficult to guess
- ✅ **No User Tracking**: No personal information, IP addresses, or tracking data is collected
- ✅ **Client-Side Only**: All code runs in your browser (when using the base version)
- ❌ **No Encryption**: Messages are stored in plain text
- ❌ **Shared Access**: Anyone with the chat link can read all messages
- ❌ **No Authentication**: No password protection or user verification
- ❌ **Persistent Storage**: Messages are not automatically deleted

### What This App IS Good For

- Quick anonymous feedback
- Temporary coordination
- Casual conversations
- Non-sensitive information sharing

### What This App IS NOT Good For

- Sensitive personal information
- Financial data or transactions
- Medical information
- Legal communications
- Anything requiring true privacy or security

## Reporting a Vulnerability

We take security seriously. If you discover a security vulnerability:

### Where to Report

**Please do NOT report security vulnerabilities through public GitHub issues.**

Instead:
1. Email the maintainer directly (if listed in profile)
2. Open a private security advisory on GitHub
3. Contact through the repository's security tab

### What to Include

- Type of vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if you have one)

### Response Timeline

- **24 hours**: Initial acknowledgment
- **7 days**: Assessment and plan
- **30 days**: Fix deployed (for valid issues)

### Disclosure Policy

- We request you do not publicly disclose the vulnerability until we've addressed it
- We will credit you in release notes (unless you prefer to remain anonymous)
- We may request additional time for complex issues

## Security Best Practices for Users

### DO:
- Use unique chat IDs for different conversations
- Share links only with intended recipients
- Assume anyone with the link can read your messages
- Close chats when finished

### DON'T:
- Share sensitive personal information
- Use for anything requiring confidentiality
- Assume messages are encrypted
- Store important information only in the chat

## Future Security Enhancements

We're considering:
- End-to-end encryption
- Password-protected rooms
- Auto-expiring messages
- Message deletion capabilities

If you'd like to contribute these features, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Third-Party Dependencies

This app uses minimal external dependencies:
- Google Fonts (typography)
- No tracking scripts
- No analytics
- No third-party JavaScript libraries

## Updates and Patches

Security updates will be released as needed and announced in:
- GitHub releases
- README.md updates
- Security advisories (for critical issues)

---

**Remember**: This app is designed for convenience, not security. For truly private communications, use end-to-end encrypted messaging apps like Signal or WhatsApp.
