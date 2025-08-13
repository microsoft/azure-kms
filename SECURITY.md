<!-- BEGIN MICROSOFT SECURITY.MD V0.0.9 BLOCK -->

# Security Policy

## Reporting a Vulnerability

**We take the security of Azure Key Management Service (KMS) very seriously.** If you believe you have found a security vulnerability, please report it to us as described below.

### ⚠️ Important: Do Not Report Security Issues Publicly

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.** This could potentially expose the vulnerability to malicious actors before we have a chance to address it.

### How to Report Security Issues

#### Option 1: Microsoft Security Response Center (MSRC) - Recommended

For the most secure and efficient reporting process, please submit your security vulnerability report to the Microsoft Security Response Center (MSRC):

- **Online Portal**: [https://msrc.microsoft.com/create-report](https://aka.ms/security.md/msrc/create-report)
- **Email**: [secure@microsoft.com](mailto:secure@microsoft.com)

#### Option 2: Encrypted Email Submission

If you prefer to submit via encrypted email:

1. Download our PGP key from the [Microsoft Security Response Center PGP Key page](https://aka.ms/security.md/msrc/pgp)
2. Encrypt your report using our public PGP key
3. Send the encrypted report to [secure@microsoft.com](mailto:secure@microsoft.com)

### What to Include in Your Report

To help us triage and address your report more efficiently, please include the following information:

#### Required Information
- **Vulnerability Type**: Buffer overflow, SQL injection, cross-site scripting, cryptographic weakness, etc.
- **Affected Component**: Specific module, API endpoint, or functionality
- **Severity Assessment**: Impact level (Critical, High, Medium, Low)
- **Attack Vector**: How the vulnerability could be exploited
- **Proof of Concept**: Reproducible steps or exploit code (if available)

#### Additional Details (if available)
- **Source Code Location**: File paths, line numbers, or commit hashes
- **Version Information**: Affected version(s) of the software
- **Environment Details**: Operating system, dependencies, configuration
- **Impact Assessment**: Potential consequences of exploitation
- **Suggested Fix**: Your recommendations for addressing the issue

### Response Timeline

- **Initial Response**: Within 24 hours of receiving your report
- **Status Updates**: Regular updates on the progress of vulnerability assessment
- **Resolution**: Timeline depends on severity and complexity of the issue

If you don't receive a response within 24 hours, please follow up via email to ensure we received your original message.

## Security Best Practices

### For Contributors
- Follow secure coding practices and guidelines
- Review code for potential security issues before submitting
- Use the provided security scanning tools in CI/CD pipelines
- Report any suspicious activity or potential vulnerabilities immediately

### For Users
- Keep your Azure KMS installation updated to the latest version
- Use strong, unique API keys and credentials
- Implement proper access controls and role-based permissions
- Monitor audit logs for suspicious activities
- Follow Azure security best practices

## Vulnerability Disclosure Policy

Microsoft follows the principle of **Coordinated Vulnerability Disclosure (CVD)**. This means:

1. **Private Reporting**: Security issues are reported privately to our security team
2. **Assessment**: We assess the vulnerability and develop a fix
3. **Coordination**: We coordinate with affected parties and security researchers
4. **Public Disclosure**: We publicly disclose the vulnerability after a fix is available

### Disclosure Timeline

- **Critical/High Severity**: 30 days from confirmation
- **Medium Severity**: 60 days from confirmation
- **Low Severity**: 90 days from confirmation

## Bug Bounty Program

We participate in the Microsoft Bug Bounty Program. More complete and detailed reports can contribute to higher bounty awards. Please visit our [Microsoft Bug Bounty Program](https://aka.ms/security.md/msrc/bounty) page for more details about active programs and eligibility.

## Security Contacts

- **Primary**: [secure@microsoft.com](mailto:secure@microsoft.com)
- **PGP Key**: [Microsoft Security Response Center PGP Key](https://aka.ms/security.md/msrc/pgp)
- **MSRC Portal**: [https://msrc.microsoft.com](https://www.microsoft.com/msrc)

## Additional Resources

- [Microsoft Security Response Center](https://www.microsoft.com/msrc)
- [Azure Security Documentation](https://docs.microsoft.com/azure/security/)
- [Microsoft Security Blog](https://www.microsoft.com/security/blog/)
- [Azure Compliance Documentation](https://docs.microsoft.com/azure/compliance/)

## Language Preference

We prefer all security-related communications to be in English to ensure proper understanding and response.

## Policy

Microsoft follows the principle of [Coordinated Vulnerability Disclosure](https://aka.ms/security.md/cvd).

**Thank you for helping keep Azure KMS secure!** Your responsible disclosure helps protect our users and the broader community.

<!-- END MICROSOFT SECURITY.MD BLOCK -->