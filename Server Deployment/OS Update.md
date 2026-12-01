# Server Setup, Backup & Maintenance Documentation

## 1. Server Information & Initial Checks

### 1.1 Start a Screen Session

```bash
screen -S server-maintenance
```

To detach from the screen session:

```bash
Ctrl + A, then D
```

To reconnect:

```bash
screen -r server-maintenance
```

### 1.2 Check Operating System

```bash
lsb_release -a
```

### 1.3 Check Running Services

```bash
systemctl list-units --type=service --state=running
```

---

## 2. Operating System Update & Upgrade

### 2.1 Update Existing Packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt dist-upgrade -y
sudo apt autoremove -y
```

### 2.2 Install Update Manager

```bash
sudo apt install -y update-manager-core
```

### 2.3 Check LTS Upgrade Configuration

```bash
grep Prompt /etc/update-manager/release-upgrades
```

Expected output:

```bash
Prompt=lts
```

### 2.4 Upgrade Ubuntu to the Next LTS Release

```bash
sudo do-release-upgrade
```

**Note:** Take a complete server backup before performing an OS upgrade. Check application, Node.js, MongoDB, PM2 and Nginx compatibility before proceeding.

---

## 3. SSH Keys Backup

- [ ] Backup SSH private and public keys.
- [ ] Backup authorized keys.
- [ ] Note down SSH configuration.
- [ ] Verify SSH access before making changes.

Important locations:

```bash
/root/.ssh/
/home/ubuntu/.ssh/
```

Check SSH files:

```bash
ls -la ~/.ssh/
```

---

## 4. Cron Jobs Backup

Check existing cron jobs:

```bash
crontab -l
```

Backup current user's cron jobs:

```bash
crontab -l > ~/crontab-backup.txt
```

Check root cron jobs:

```bash
sudo crontab -l
```

Backup root cron jobs:

```bash
sudo crontab -l > ~/root-crontab-backup.txt
```

Check system-level cron jobs:

```bash
ls -la /etc/cron.d/
ls -la /etc/cron.daily/
ls -la /etc/cron.hourly/
ls -la /etc/cron.weekly/
```

Additional cron configuration:

```bash
/etc/crontab
/var/spool/cron/crontabs/
```

- [ ] Backup user cron jobs.
- [ ] Backup root cron jobs.
- [ ] Backup system-level cron configurations.

---

## 5. PM2 Backup & Process Management

### 5.1 Check Running PM2 Processes

```bash
pm2 list
```

### 5.2 Save Current PM2 Process Configuration

```bash
pm2 save
```

### 5.3 Backup PM2 Configuration

```bash
cp ~/.pm2/dump.pm2 ~/pm2-backup.json
```

Important PM2 location:

```bash
~/.pm2/
```

### 5.4 Restore PM2 Processes

```bash
pm2 resurrect
```

### 5.5 Start Staging Backend

```bash
pm2 start "npm start" --name "staging_backend"
```

Save the updated PM2 process list:

```bash
pm2 save
```

- [ ] Backup PM2 process configuration.
- [ ] Note down application process names.
- [ ] Note down application working directories.
- [ ] Verify PM2 startup configuration.

---

## 6. Application & Folder Locations

Maintain a list of all application directories and important server paths.

### Application Locations

| Application | Folder Location |
|---|---|
| Production Backend | `/home/ubuntu/` |
| Staging Backend | `/home/ubuntu/` |
| Other Applications | To be updated |

### Important System Locations

| Purpose | Location |
|---|---|
| SSH Keys | `~/.ssh/` |
| PM2 Configuration | `~/.pm2/` |
| Nginx Configuration | `/etc/nginx/` |
| Nginx Sites Available | `/etc/nginx/sites-available/` |
| Nginx Sites Enabled | `/etc/nginx/sites-enabled/` |
| Cron Configuration | `/etc/cron.d/` |
| System Cron | `/etc/crontab` |
| MongoDB Configuration | `/etc/mongod.conf` |
| MongoDB Data | `/var/lib/mongodb/` |
| Application Logs | Application-specific |

- [ ] Document
