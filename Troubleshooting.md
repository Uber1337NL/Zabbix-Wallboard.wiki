
## Troubleshooting Common Issues

#### "No active API login" Error

**Cause**: Invalid credentials or API user doesn't exist
**Solution**:

1. Verify environment variables are set correctly
2. Check Zabbix user exists and has API access
3. Check Zabbix API endpoint URL is correct

#### "API Error: Permission denied"

**Cause**: Zabbix user lacks necessary permissions
**Solution**:

1. Grant "Zabbix User" or higher role to API user
2. Ensure user has access to required host groups

#### Session Expires Immediately

**Cause**: Incorrect session configuration
**Solution**:

1. Check `COOKIE_SECURE` is `false` if not using HTTPS
2. Verify session directory is writable: `ls -la /var/lib/php/sessions`
3. Check PHP session configuration: `php -i | grep session`

#### Environment Variables Not Loading

**Cause**: Web server configuration not applied
**Solution**:

**Apache**:

```bash
sudo a2enmod env
sudo systemctl restart apache2
```

**Nginx**:

```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl restart php8.2-fpm
```

#### SSL Certificate Verification Failed

**Cause**: Self-signed certificate or CA not trusted
**Solution**:

1. For development: Set `VERIFY_SSL => false` in config
2. For production: Add CA certificate to system trust store
3. Alternative: Update `CURLOPT_CAINFO` with CA bundle path

#### "Invalid CSRF token" Error

**Cause**: Session expired or cookies blocked
**Solution**:

1. Check browser allows cookies
2. Increase session lifetime in config
3. Clear browser cookies and try again

### Debug Mode

Enable debugging in `index.php`:

```php
ini_set('display_errors', '1');
error_reporting(E_ALL);
```

Check error logs:

**Apache**:

```bash
tail -f /var/log/apache2/wallboard_error.log
```

**Nginx**:

```bash
tail -f /var/log/nginx/wallboard_error.log
tail -f /var/log/php8.2-fpm.log
```

### Performance Tuning

#### Enable OPcache

Edit `php.ini`:

```ini
opcache.enable=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=4000
opcache.revalidate_freq=60
```

#### Enable Browser Caching

See Nginx/Apache configuration examples above for static file caching.

#### Database Connection Pooling

Zabbix API handles this internally, no configuration needed.

## Support

For issues, questions, or contributions:

- **Issues**:[GitHub Issues](https://github.com/Uber1337NL/zabbix-wallboard/issues)
- **Documentation**: [GitHub Wiki](https://github.com/Uber1337NL/zabbix-wallboard/wiki)

## License

MIT License

## Credits

- Original Author: Uber1337NL
- Contributors: dranktaxi.nl en thuisbezorgd.nl
- Built with: PHP, jQuery, Zabbix API

