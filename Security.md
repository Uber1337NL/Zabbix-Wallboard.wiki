## Security Features

### Version 2.0 Security Improvements

1. **CSRF Protection**: All state-changing operations require valid CSRF tokens
2. **XSS Prevention**: All output is properly escaped using `htmlspecialchars()`
3. **Secure Password Storage**:
   - Upgraded from AES-256-CBC to AES-256-GCM (authenticated encryption)
   - Encryption keys stored in session, not cookies
4. **Input Validation**: All user inputs are validated and sanitized
5. **SSL Certificate Verification**: Enabled by default (configurable)
6. **Secure Session Configuration**:
   - HttpOnly cookies
   - Secure flag for HTTPS
   - SameSite=Strict
   - Strict mode enabled
7. **Environment Variables**: Sensitive credentials moved to environment variables
8. **Error Handling**: Errors logged, not displayed to users
9. **Type Safety**: Strict typing enabled throughout
10. **SQL Injection Prevention**: Parameterized queries (via Zabbix API)
11. No more MetroUI: Removed the MetroUI JavaScript and Font libraries
12. Updated jQuery from 3.7.0 to 4.0.0

### Security Best Practices

1. **Use HTTPS**: Always run behind HTTPS in production
2. **Keep PHP Updated**: Use PHP 8.1 or higher
3. **Restrict File Permissions**:

   ```bash
   chmod 640 config.php .env
   chmod 755 classes/
   chmod 644 classes/*.php
   ```

4. **Enable SSL Verification**: Set `VERIFY_SSL` to `true` in production
5. **Use Strong Passwords**: For Zabbix API user
6. **Limit API User Permissions**: Create dedicated read-only user for wallboard
7. **Regular Updates**: Keep all dependencies updated
