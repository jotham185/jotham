# Jotham Portfolio

Personal portfolio site for Jotham.

## Links

- **Live (VPS/main):** https://jotham.wapmaster.xyz
- **GitHub repo:** https://github.com/jotham185/jotham
- **GitHub Pages:** https://jotham185.github.io/jotham/ (enable in GitHub Pages settings)

## VPS Deployment

- **Host:** 162.35.31.165
- **SSH key (local):** `/home/wap/Desktop/vps source code/mbh_vps_ed25519`
- **Web root:** `/var/www/jotham/index.html`
- **Nginx config:** `/etc/nginx/sites-available/jotham.wapmaster.xyz` (symlinked in `sites-enabled`)

## Update workflow

1. Edit `index.html` locally (`/home/wap/projects/jothamportfolio/index.html`)
2. Deploy to VPS: copy to `/var/www/jotham/index.html`
3. Push to GitHub (`main`) to update the repo/GitHub Pages
