# SECURITY WARNING

⚠️ **CRITICAL SECURITY NOTICE**

This login page collects and stores passwords in plain text. This is:

1. **Extremely insecure** - Passwords should NEVER be stored in plain text
2. **Illegal in many jurisdictions** - Violates data protection laws (GDPR, CCPA, etc.)
3. **Unethical** - Violates user privacy and trust

## Proper Implementation Recommendations:

### INSTEAD OF STORING PASSWORDS:
1. **Use OAuth** (Google Sign-In, Facebook Login, etc.)
2. **Implement proper authentication** with hashed passwords
3. **Request access** and provide credentials via secure channels

### If you must proceed:
1. Deploy on HTTPS only
2. Regularly delete the credentials.xlsx file
3. Inform users about this insecure practice
4. Consider legal implications

## Setup Instructions:
1. Upload all files to your PHP-enabled web server
2. Ensure the server has write permissions for the directory
3. Access index.html through your web browser

## Files Created:
- `credentials.xlsx` - Contains collected credentials (CSV format)
- `login_log.txt` - Additional log file

## Legal Disclaimer:
By using this code, you acknowledge that you are responsible for:
- Any legal violations
- Security breaches
- Ethical implications
- User privacy violations