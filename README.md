# 📋 README: Home Assistant backup to PBS through NFS

## 🌟 Objective
Automate the backup of the Home Assistant OS snapshots to a shared NFS directory on a Proxmox Backup Server (PBS), for archiving and long-term retention.

---

## 💪 Components

| Element | Detail |
|----------------------|----------------------------------|
| 🏠 Home Assistant OS | IP: `192.168.20.80` |
| 💻 PBS | IP: `192.168.10.101` |
| 📂 Target directory | `/mnt/ssd4to/ha/` on PBS |
| 📁 HA mount point | `/mnt/backup` (mounted through NFS) |

---

## 💠 1. PBS side: NFS share configuration

### A. Install the NFS server
```bash
apt update
apt install nfs-kernel-server
```

### B. Define the export
Modify `/etc/exports`:
```bash
/mnt/ssd4to 192.168.20.80/32(rw,sync,no_subtree_check,no_root_squash)
```
Then:
```bash
exportfs -ra
systemctl enable --now nfs-server
```

---

## 📪 2. Home Assistant side: mounting the NFS share

In the HA terminal:
```bash
mkdir -p /mnt/backup
mount -t nfs 192.168.10.101:/mnt/ssd4to /mnt/backup
```
Check with:
```bash
ls /mnt/backup
```

---

## ♻️ 3. Automatic rotation: keep only the **last 10 files**

### Script `cleanup_backups.sh`

```bash
#!/bin/bash
cd /mnt/ssd4to/ha || exit 1
ls -1t *.tar 2>/dev/null | tail -n +11 | xargs -r rm --
```

Make executable:
```bash
chmod +x /home/scripts/cleanup_backups.sh
```

Scheduling with cron:
```bash
crontab -e
```
Add:
```bash
0 4 * * * /home/scripts/cleanup_backups.sh >> /var/log/ha_backup_rotation.log 2>&1
```

---

## ✅ Final result

- Every night, Home Assistant can create a snapshot.
- The backups are copied manually or automatically to PBS in `/mnt/ssd4to/ha/`.
- A script keeps only the **last 10 files** to avoid filling the disk space.

---

# 📊 Additional notes

- Test the NFS mount at each Home Assistant reboot if it is not persistent.
- Possibility to add a Telegram notification to confirm the success of the backup.

