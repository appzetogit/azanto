# Azanto — server access & ops handoff

Last updated 2026-11-30. Read this first in a new session that touches the live servers.

> **No passwords in this file, ever.** Access is SSH key only. The key on this PC is
> `~/.ssh/id_ed25519` (comment `quick-drop-deploy`). Claude never logs in with a password;
> if a server refuses the key, the user adds it (see "Adding the key" below).

## The two live servers

They are **separate machines with separate databases**. Check which one a domain points to
(`nslookup <domain>`) before changing anything.

| | goazanto.com (main) | azanto.buytogetherindia.com |
|---|---|---|
| SSH | `ssh root@189.72.155.88` | `ssh root@145.223.21.188` |
| Host | `srv2166327` (CloudPanel) | `srv1764361` |
| Backend dir | `/home/goazanto/azanto/Backend` | `/opt/azanto/Backend` |
| `.env` | `/home/goazanto/azanto/Backend/.env` | `/opt/azanto/Backend/.env` |
| pm2 app | `azanto-api`, runs as **user `goazanto`** | `azanto-api`, runs as root |
| pm2 binary | `/home/goazanto/.nvm/versions/node/v22.23.5/bin/pm2` | `pm2` on root's PATH |
| Port | 5015 | 5015 |
| Frontend (static) | `/home/goazanto/htdocs/goazanto.com` | — |
| nginx | `/etc/nginx/sites-enabled/goazanto.com.conf` | — |
| Logs | `/home/goazanto/logs/pm2/azanto-api.{out,error}.log`, nginx access logs in `/home/goazanto/logs/nginx/` | `pm2 logs azanto-api` |
| Deployed commit | `/home/goazanto/azanto/DEPLOYED_COMMIT` → **7222d24** | `/opt/azanto/DEPLOYED_COMMIT` |
| Backups | `/home/goazanto/backups/pre-<commit>-<ts>/` | `/opt/azanto/backups/pre-<commit>-<ts>/` |

Neither backend dir is a git checkout. 145.223.21.188 also runs ~50 other apps: **never
`pm2 restart all`**, reload only `azanto-api`.

### Running pm2 on goazanto.com (non-root user)

```sh
su goazanto -c 'export PATH=/home/goazanto/.nvm/versions/node/v22.23.5/bin:$PATH; pm2 ls'
su goazanto -c 'export PATH=/home/goazanto/.nvm/versions/node/v22.23.5/bin:$PATH; pm2 reload azanto-api'
curl -s localhost:5015/health
```

## How a backend deploy is done (file copy)

1. Diff the commits: `git diff --name-only <DEPLOYED_COMMIT> <new>`.
2. Confirm the server's copies match `<DEPLOYED_COMMIT>` (compare `md5sum` with `\r` stripped —
   the repo has CRLF, the server LF). If anything differs, stop and find out why.
3. Malware check on the incoming diff (see below).
4. Back up the files being replaced to `backups/pre-<new>-<ts>/`, copy the new ones in
   (LF line endings), `chown goazanto:goazanto` on goazanto.com.
5. Write the new commit to `DEPLOYED_COMMIT`, reload `azanto-api`, check `/health` and the
   error log.

Gotchas from Git Bash on Windows: `tar -f C:/...` fails (it reads `C:` as a host) — `cd` in and
use a relative path or `--force-local`; join file lists with spaces before putting them in a
remote `ssh "..."` script. Deploys to live servers need the user's explicit OK each time.

The frontend on goazanto.com was built locally (`Frontend/dist`) and copied to htdocs. The build
env (`VITE_API_BASE_URL=https://goazanto.com/api/v1`, Firebase / maps keys) is **not** in the
repo, so don't rebuild without getting those values first.

## Security notes

- **Nov 2026 repo-poisoning malware.** Before any pull/deploy, check incoming changes for:
  `init` files in `Backend/` or `Frontend/`, `node init &&` in package.json scripts, very long
  lines in `vite.config.js`, strings `_0x5098` or `var z = '-n9000'`, and `.env` removed from
  `.gitignore`. Details: `SECURITY_INCIDENT.md`.
- **Mock OTP is ON in production on both servers**: `USE_DEFAULT_OTP=true` +
  `ALLOW_INSECURE_DEFAULT_OTP=true`. Every phone in every app (customer, restaurant, rider, taxi)
  logs in with **1234** and no OTP SMS is sent. Turn off (delete both lines, reload) once SMS
  delivery works.
- Always-1234 QA numbers (any environment): `7470311228`, `8120743311`, `7470311226`,
  `7470311227`, `7470311229` (`Backend/src/core/otp/otp.service.js`).
- The goazanto.com root password was pasted into a chat on 2026-11-28 — it should be changed.

## Adding the key to a server

The user logs in once with their password and runs:

```sh
mkdir -p ~/.ssh && echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIG1I/usEcZ8urJZnlRYCVLRXlhig2Z59hLUAKmP8NPs7 quick-drop-deploy" >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
```

## Repos

- **Backend + web**: this repo, `D:\projects\azanto` (branch `main`).
- **Flutter apps** (User, Restaurant, Delivery): `github.com/Akshatk88/Azanto-Apps`, cloned at
  `D:\projects\Azanto-Apps`. API base is `https://goazanto.com/api/v1`. Flutter is not installed
  on this PC, so app changes can't be compiled here.

## Useful live URLs

- Admin: https://goazanto.com/admin/food
- Privacy / Terms / Support: https://goazanto.com/privacy, /terms, /support
- Health: https://goazanto.com/health

## Recent changes and open items (as of 2026-11-30)

Done:
- goazanto.com backend at **7222d24**: restaurants can permanently delete their own menu items
  (`DELETE /food/restaurant/foods/:id`).
- Restaurant app (Azanto-Apps `main`, f1ee164): handles the 200 `pendingApproval` login reply and
  blocks a double OTP verify. That bug caused "OTP not found" for unapproved restaurants.
- Support page email is now `azantoofficial@gmail.com`: saved as Help & Support content in the
  goazanto.com DB (editable in admin → Pages & Social Media → Help & Support Content).

Open:
- The support email change in `Frontend/src` (HelpSupportPage.jsx, Help.jsx, OrderHelp.jsx) is
  **not committed**, and the food app's Help pages on the live site still show the old address
  until the frontend is rebuilt.
- Support hotline is still the placeholder `+91 99999 88888`.
- Not deployed to goazanto.com: cecb8f5 (taxi support ticket `titleId` optional).
- The restaurant app fix needs a new app build to reach phones.
- Restaurant **Ak Store** (`9479300342`) is still `pending` approval.
- Turn mock OTP off once SMS works; change the goazanto.com root password.
