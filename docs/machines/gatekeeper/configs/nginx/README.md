# Nginx Configuration Management

## Directory Structure

Live vhosts live in `/etc/nginx/conf.d/` (one file per app/subdomain, plus
`nginx.conf` for upstreams and the stream block). `/etc/nginx/sites-available/`
and `sites-enabled/` are unused (empty).

Repo mirror of the live config: [configs/nginx/](configs/nginx/)
(`nginx.conf` + `conf.d/`, mirrored 1:1).

**LogKeep blue/green slot:** live `conf.d/logkeep.conf` is a *symlink* to
`/etc/nginx/logkeep-configs/blue.conf` (app on `127.0.0.1:8000`); switching to
the green slot means re-pointing the symlink at
`logkeep-configs/green.conf` (app on `127.0.0.1:8002`), then
`sudo nginx -t && sudo systemctl reload nginx`. The mirror stores the slot
files under `logkeep-configs/` and `conf.d/logkeep.conf` holds the contents of
the currently active slot (blue).

## SSL Certificates

Managed by **Let's Encrypt** via certbot:
- Auto-renewal enabled via systemd timer
- Certificates stored in `/etc/letsencrypt/live/`
- Nginx configs reference certs with "managed by Certbot" comments

### Renewal Process
```bash
# Check certificate status
sudo certbot certificates

# Manual renewal (not Usually needed - auto-renews)
sudo certbot renew

# Test renewal
sudo certbot renew --dry-run
```

## Configuration Management

### Workflow
1. Edit the vhost in the repo mirror (`docs/machines/gatekeeper/configs/nginx/`)
2. Copy it to the gatekeeper: `sudo cp <file> /etc/nginx/conf.d/<file>`
   (or edit live first, then sync the mirror back before committing)
3. Test: `sudo nginx -t`
4. Reload: `sudo systemctl reload nginx`
5. Commit the mirror change to the homelab repo

### Adding a New Site

```bash
# 1. Create /etc/nginx/conf.d/example.com (see template below)
# 2. Get SSL certificate
sudo certbot --nginx -d example.com
# 3. Test and reload
sudo nginx -t && sudo systemctl reload nginx
# 4. Mirror the new conf into the repo and commit
```

### Removing a Site

```bash
# 1. Remove the vhost
sudo rm /etc/nginx/conf.d/example.com

# 2. Test and reload
sudo nginx -t && sudo systemctl reload nginx

# 3. Revoke certificate (optional)
sudo certbot revoke --cert-name example.com

# 4. Remove the conf from the repo mirror and commit
```

## Standard Configuration Template

```nginx
server {
    server_name example.com;

    # Logging
    access_log /var/log/nginx/example.com.access.log;
    error_log /var/log/nginx/example.com.error.log;

    # Proxy settings
    location / {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $host;
        
        proxy_pass http://127.0.0.1:PORT;
        
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    # SSL configuration (added by certbot)
    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}

# HTTP to HTTPS redirect
server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}
```

## Security Best Practices

1. **SSL/TLS** - All sites must use HTTPS (certbot managed)
2. **Headers** - Include security headers (X-Forwarded-For, X-Forwarded-Proto)
3. **Upstream** - Only bind to 127.0.0.1 for application ports
4. **Logs** - Separate access/error logs per site
5. **Updates** - Keep nginx and certbot updated

## Monitoring

Nginx metrics exported to Prometheus via:
- **monitoring-nginx-exporter** (port 9113)
- Scraped by monitoring-prometheus
- Alerts configured for:
  - High error rates
  - Certificate expiration (< 30 days)
  - Service unavailability

## Troubleshooting

```bash
# Check nginx status
sudo systemctl status nginx

# Test configuration
sudo nginx -t

# View error logs
sudo tail -f /var/log/nginx/error.log

# View site-specific logs
sudo tail -f /var/log/nginx/SITENAME.access.log

# Reload configuration
sudo systemctl reload nginx

# Restart nginx
sudo systemctl restart nginx

# Check SSL certificate
sudo certbot certificates

# Check which ports are listening
sudo ss -tlnp | grep nginx
```

## Future Improvements

- [ ] Containerize nginx (optional - current systemd setup works well)
- [ ] Centralized logging to Loki (currently file-based)
- [ ] Rate limiting configuration
- [ ] WAF/ModSecurity integration
- [ ] HTTP/3 support
- [ ] Automated config testing in CI/CD

## References

- Nginx docs: https://nginx.org/en/docs/
- Let's Encrypt: https://letsencrypt.org/docs/
- Certbot: https://eff-certbot.readthedocs.io/
