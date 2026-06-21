# God Cloud Theme — Installation

A custom theme for the Pterodactyl Panel, branded for **God Cloud** (https://panel.godcloud.site).
Services shown on the dashboard: **Minecraft** and **Bot Hosting** only.

## 1. Upload

Copy the contents of this archive into the root of your Pterodactyl install
(`/var/www/pterodactyl`), letting the folders merge with the existing ones:

    app/         -> merges into /var/www/pterodactyl/app
    public/      -> merges into /var/www/pterodactyl/public
    resources/   -> merges into /var/www/pterodactyl/resources
    tailwind.config.js -> overwrites /var/www/pterodactyl/tailwind.config.js

> Tip: back up the originals first, e.g. `cp -r resources resources.bak`.

## 2. Build the frontend

From `/var/www/pterodactyl`:

    yarn install
    yarn build:production        # or: yarn run build:production

Then clear the panel cache:

    php artisan view:clear
    php artisan config:clear

Hard-refresh the browser (Ctrl+F5) to bypass cached assets.

## 3. Set your panel name (shows in the sidebar logo & page title)

In `/var/www/pterodactyl/.env`:

    APP_NAME="God Cloud"

Then: `php artisan config:clear`

## Notes

- **Your VPS IP (82.41.67.32)** is NOT set in the theme. Server IPs come from the
  Pterodactyl database automatically. Configure it in the admin panel under
  **Admin → Nodes → (your node) → FQDN/IP**, and add it as an **Allocation**
  (Admin → Nodes → Allocations). The theme then displays each server's IP:port on its own.
- The "Order server" / "Order bot" buttons link to https://panel.godcloud.site.
  Change them in `resources/scripts/components/dashboard/DashboardContainer.tsx`
  if you have a separate store/billing URL.
- This theme overwrites core panel frontend files. After a panel **upgrade** you must
  re-apply it and rebuild.
