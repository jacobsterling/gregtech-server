# VPS: backup world to GitHub, then reset to clean state

This guide assumes you connect as root:

```bash
ssh root@195.110.59.209
```

## 0) Locate your server directory on the VPS

If you’re not sure where the server lives:

```bash
ps aux | egrep -i "forge-1\\.7\\.10|minecraft_server|server\\.jar" | grep -v egrep
```

Then `cd` into the folder that contains `startserver.sh` and the `World/` directory.

## 1) Stop the server cleanly

### If you use systemd (recommended)

```bash
systemctl list-units --type=service | grep -i minecraft || true
# Example if your unit is minecraft.service:
systemctl stop minecraft.service
```

### If you run it in screen/tmux

Stop it from the console if possible; otherwise:

```bash
pkill -f "forge-1.7.10-10.13.4.1614" || true
pkill -f "minecraft_server.1.7.10" || true
```

Verify it’s stopped:

```bash
ps aux | egrep -i "forge-1\\.7\\.10|minecraft_server|server\\.jar" | grep -v egrep || true
```

## 2) Push the updated `World/` to GitHub

If the server directory is already a git clone of this repo:

```bash
git remote -v
git status --porcelain=v1
git add -A World
git commit -m "Update world save (VPS)" || true
git pull --rebase
git push
```

If it is **not** a git repo yet, do this in a clean folder (example `/opt/gregtech-server`):

```bash
mkdir -p /opt/gregtech-server
cd /opt/gregtech-server
git clone https://github.com/jacobsterling/gregtech-server .
rsync -a --delete /path/to/your/current/server/World/ ./World/
git add -A World
git commit -m "Import world save (VPS)"
git push
```

## 3) Reset VPS to a clean server state

Goal: remove the current server directory and re-clone from GitHub (keeping the world tracked in git).

Pick a safe target directory, e.g. `/opt/gregtech-server`:

```bash
export SERVER_DIR=/opt/gregtech-server
mkdir -p \"$SERVER_DIR\"
cd \"$SERVER_DIR\"

# Safety check: refuse to run if SERVER_DIR looks dangerous
case \"$SERVER_DIR\" in
  /|/root|/home|/etc|/var|/opt) echo \"Refusing to wipe an unsafe SERVER_DIR=$SERVER_DIR\"; exit 1;;
esac

rm -rf \"$SERVER_DIR\"
mkdir -p \"$SERVER_DIR\"
cd \"$SERVER_DIR\"
git clone https://github.com/jacobsterling/gregtech-server .
```

At this point, install Java and start the server the same way you currently do (systemd, screen, etc).

## 4) Quick start (manual)

```bash
chmod +x startserver.sh
./startserver.sh
```


