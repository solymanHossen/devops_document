# Install Nginx from Official Nginx Repository (Ubuntu)

## 1. Install Required Packages

```bash
sudo apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring -y
```

## 2. Add Official Nginx Signing Key

```bash
curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
    | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null
```

## 3. Add Official Nginx Repository

```bash
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
http://nginx.org/packages/ubuntu $(lsb_release -cs) nginx" \
    | sudo tee /etc/apt/sources.list.d/nginx.list
```

## 4. Update Package List

```bash
sudo apt update
```

## 5. Install Nginx

```bash
sudo apt install nginx -y
```

## 6. Enable and Start Nginx

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

## 7. Verify Installation

```bash
nginx -v
```

Check service status:

```bash
sudo systemctl status nginx
```

## 8. Allow Nginx Through Firewall (Optional)

```bash
sudo ufw allow 'Nginx Full'
sudo ufw reload
```

## Useful Commands

### Restart Nginx

```bash
sudo systemctl restart nginx
```

### Reload Configuration

```bash
sudo systemctl reload nginx
```

### Stop Nginx

```bash
sudo systemctl stop nginx
```

### View Logs

```bash
sudo tail -f /var/log/nginx/error.log
```

```bash
sudo tail -f /var/log/nginx/access.log
```