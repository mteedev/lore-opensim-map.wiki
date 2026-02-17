# Troubleshooting

Having issues with L.O.R.E.? This guide covers common problems and their solutions.

---

## 🔍 Quick Diagnostics

Before diving into specific issues, run these quick checks:

**✅ Checklist:**
- [ ] WordPress is 5.5 or higher
- [ ] PHP is 7.4 or higher
- [ ] L.O.R.E. plugin is activated
- [ ] Database credentials are correct
- [ ] At least one region sync completed successfully
- [ ] Shortcode is spelled correctly: `[lore_map]`

---

## 🗺️ Map Issues

### Map doesn't appear / shows blank white box

**Symptoms:** Shortcode renders but no map visible, or just empty white rectangle.

**Solutions:**

1. **Check browser console for errors**
   - Right-click the page → Inspect → Console tab
   - Look for JavaScript errors in red
   - Common error: "Leaflet is not defined" → Your theme may be blocking scripts

2. **Clear browser cache**
   - Hard refresh: `Ctrl+F5` (Windows) or `Cmd+Shift+R` (Mac)
   - Or clear cache in browser settings

3. **Check for plugin conflicts**
   - Disable other plugins one by one
   - Common conflicts: caching plugins, optimization plugins, lazy-load plugins
   - If map works with plugins off, re-enable one at a time to find the culprit

4. **Verify shortcode placement**
   - Make sure `[lore_map]` is in a WordPress page/post, not a widget
   - Try adding to a fresh blank page as a test

### Map tiles don't load / gray squares everywhere

**Symptoms:** Map frame appears but shows gray tiles instead of your grid.

**Solutions:**

1. **Check Grid URL in settings**
   - Go to Settings → L.O.R.E. Map
   - Grid URL should be `yourgrid.com:8002` (no `http://`)
   - Test if `http://yourgrid.com:9000` loads in browser
   
2. **Verify Warp3D is enabled**
   - Check your `OpenSim.ini` for `[Warp3DImageModule]`
   - Make sure `Enabled = true`
   - Restart your grid if you just enabled it

3. **Test tile URL directly**
   - Try loading a tile URL in your browser: `http://yourgrid.com:9000/index.php?method=map&zoom=1&x=1000&y=1000`
   - If this doesn't load an image, the issue is with your OpenSim server, not L.O.R.E.

4. **Check CORS / Mixed Content**
   - If WordPress is HTTPS but grid is HTTP, browsers may block tiles
   - Solution: Put WordPress and grid both on HTTPS, or both on HTTP

5. **Firewall / Port blocking**
   - Make sure port 9000 (or your map tile port) is open
   - Test from outside your network

### Map is offset / regions in wrong places

**Symptoms:** Click a region but popup shows wrong name, or regions appear shifted.

**Cause:** Coordinate mismatch between database and display.

**Solution:**

1. **Re-sync regions**
   - Go to Settings → L.O.R.E. Map
   - Click "Sync Regions Now"
   - Wait for completion

2. **Check center coordinates**
   - If your grid uses coordinates around 10000 (like NWG-style grids)
   - Set Center X and Center Y to match in settings
   - Example: Center X = 10000, Center Y = 10000

---

## 🔄 Sync Issues

### "Database connection failed"

**Symptoms:** Sync button shows error about database connection.

**Solutions:**

1. **Verify credentials**
   - Double-check Database Host (IP or hostname)
   - Check Database Name (usually `robust`)
   - Verify Username and Password
   - Try credentials in phpMyAdmin to confirm they work

2. **Check MySQL is running**
   - On your OpenSim server: `sudo systemctl status mysql`
   - Or `sudo systemctl status mariadb`

3. **Firewall allowing remote connections**
   - If database is on different server than WordPress
   - MySQL port 3306 must be open
   - Check `/etc/mysql/mysql.conf.d/mysqld.cnf` → `bind-address`
   - Should be `0.0.0.0` for remote access, not `127.0.0.1`

4. **Grant remote access**
   ```sql
   GRANT SELECT ON robust.regions TO 'username'@'%' IDENTIFIED BY 'password';
   FLUSH PRIVILEGES;
   ```

### "Region not found" when clicking regions

**Symptoms:** Map loads, tiles appear, but clicking shows "Unknown Region" or "Region not found".

**Solutions:**

1. **Sync completed successfully?**
   - Go to Settings → L.O.R.E. Map
   - Check if "X regions synced successfully" message appears
   - If not, click "Sync Regions Now"

2. **Check database table**
   - Via phpMyAdmin, open WordPress database
   - Look for table `wp_lore_regions` (or your prefix)
   - Verify it has rows with region data
   - If empty, sync failed - check database credentials

3. **Coordinate conversion issue**
   - This was fixed in v1.2.4+
   - Make sure you're running L.O.R.E. v1.0.0 or later
   - Update to latest version if needed

### Sync times out / doesn't complete

**Symptoms:** Progress bar stops partway, or "timeout" error appears.

**Solutions:**

1. **This should never happen with batch sync!**
   - L.O.R.E. v1.0.0+ uses batch sync (50 regions at a time)
   - Each batch completes in ~2 seconds
   
2. **If it does happen:**
   - Increase PHP `max_execution_time`: Edit `php.ini` → `max_execution_time = 300`
   - Increase PHP memory: `memory_limit = 256M`
   - Restart web server after changes

3. **Network issues**
   - If database is on slow/distant server
   - Check network connection between WordPress and database server
   - Try syncing during low-traffic time

### Some regions don't sync / missing regions

**Symptoms:** Map shows most regions but some are missing.

**Solutions:**

1. **Check region flags in database**
   - Some regions may be marked as offline/disabled
   - L.O.R.E. syncs all regions from the `regions` table
   - Check OpenSim database: `SELECT regionName, flags FROM regions WHERE regionName = 'MissingRegion';`

2. **Variable-size regions (megaregions)**
   - Megaregions store only the anchor coordinate (lower-left corner)
   - Clicking other tiles in a 4x4 megaregion may show "Unknown Region"
   - This is normal OpenSim behavior - click lower-left corner

3. **Region name has special characters**
   - Regions with quotes, slashes, or special characters may fail to sync
   - Check region names in database for odd characters

---

## 🔘 Popup / Teleport Issues

### Teleport button doesn't open viewer

**Symptoms:** Click "Teleport" but nothing happens, or browser asks to download a file.

**Solutions:**

1. **Viewer not configured for hop:// protocol**
   - Windows: Viewer should register `hop://` protocol on install
   - If not working: Reinstall viewer or set as default OpenSim handler
   
2. **Browser blocking protocol**
   - Some browsers ask for permission first
   - Chrome/Firefox: Check top-left for "Allow" prompt
   - Make sure you clicked "Always allow"

3. **Malformed hop:// URL**
   - Check Grid URL in settings has correct format
   - Should be `yourgrid.com:8002` not `http://yourgrid.com:8002`

4. **Test manually**
   - Try this in browser: `hop://yourgrid.com:8002/RegionName/128/128/25`
   - If this works but button doesn't, report as bug

### "Join Free Today" button missing

**This is normal!** The button only appears if you've set a Registration URL in settings.

**To add it:**
1. Go to Settings → L.O.R.E. Map
2. Fill in Registration URL (e.g., `https://yourgrid.com/register`)
3. Save Settings
4. Button will now appear in all popups

---

## 🎨 Appearance Issues

### Colors don't change

**Symptoms:** Changed colors in settings but map still shows default blue/purple.

**Solutions:**

1. **Clear all caches**
   - WordPress cache (if using WP Super Cache, W3 Total Cache, etc.)
   - Browser cache (`Ctrl+F5` or `Cmd+Shift+R`)
   - CDN cache (if using Cloudflare, etc.)

2. **Check CSS is loading**
   - View page source
   - Search for `lore.css`
   - Verify version number matches current plugin version
   - If old version, cache issue

3. **Save settings again**
   - Sometimes WordPress doesn't commit changes
   - Click "Save Settings" button again
   - Refresh map page

### Featured region marker doesn't appear

**Solutions:**

1. **Region name must match exactly**
   - Case-sensitive: `Welcome` ≠ `welcome`
   - Check exact spelling in database
   - No extra spaces before/after name

2. **Region must be synced**
   - Featured region must exist in synced region list
   - Do a manual sync if you just added the region

3. **Marker style set to "None"**
   - Check Featured Region settings
   - Make sure Marker Style is NOT "None"

---

## ⏰ Auto-Sync Issues

### Auto-sync not running

**Symptoms:** Checkbox is enabled but regions never update automatically.

**Solutions:**

1. **Check WordPress Cron**
   - WordPress cron runs on page visits
   - If your site has low traffic, cron may not fire
   - Solution: Set up real cron job on server

2. **Verify schedule**
   - Settings should show "⏰ Next automatic sync: [date/time]"
   - If this doesn't appear, save settings again to re-schedule

3. **Check error logs**
   - WordPress error log (usually in `/wp-content/debug.log`)
   - Look for "L.O.R.E. Auto-Sync:" messages
   - Errors will indicate what failed

4. **Plugin conflict**
   - Some caching/optimization plugins disable WordPress cron
   - Check plugin settings for cron-related options

### Auto-sync runs but doesn't update regions

**Solutions:**

1. **Database credentials changed?**
   - If you changed your Robust database password
   - Update in L.O.R.E. settings
   - Auto-sync will start working again

2. **Check logs**
   - Look for "Successfully synced X regions" in error log
   - If sync runs but syncs 0 regions, database issue

---

## 🔌 Plugin Conflicts

**Known conflicts:**

- **Caching plugins** (WP Super Cache, W3 Total Cache): May cache old map version → Clear cache after changes
- **Lazy load plugins**: May prevent map from loading → Exclude L.O.R.E. from lazy load
- **Minification plugins**: May break JavaScript → Exclude `lore.js` from minification
- **Security plugins**: May block Leaflet CDN → Whitelist unpkg.com

**To test for conflicts:**
1. Disable all other plugins
2. Activate only L.O.R.E.
3. Test map
4. Re-enable plugins one by one
5. When map breaks, you found the conflict

---

## 🐛 Reporting Bugs

If none of these solutions work:

1. **Check if it's already reported:** [GitHub Issues](https://github.com/mteedev/lore-opensim-map/issues)
2. **Create a new issue** with:
   - L.O.R.E. version number
   - WordPress version
   - PHP version
   - Browser and version
   - Exact error message (screenshot helps!)
   - Steps to reproduce

---

## 💬 Getting Help

- **FAQ:** [Read the FAQ](FAQ) for common questions
- **Discussions:** Ask in [GitHub Discussions](https://github.com/mteedev/lore-opensim-map/discussions)
- **Issues:** Report bugs via [GitHub Issues](https://github.com/mteedev/lore-opensim-map/issues)

---

**Still stuck?** Don't give up! The OpenSim community is helpful - ask in discussions! 🤝