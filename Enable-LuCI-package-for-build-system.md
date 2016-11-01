1. Change directory to OpenWRT build root
2. Update LUCI dependencies:
   - run `./scripts/feeds update packages luci`
   - run `./scripts/feeds install -a -p luci`
3. Run `make menuconfig`
   - You will find all components in the "LuCI" menu.
   - In menuconfig change:
      - Target System
      - Subtarget
      - Target Profile
      - Base system
      - firewall
      - Choose firewall: new uci firewall
      - Administration
         - LuCI Components
            - luci-admin-full: Y
            - luci-app-ddns: Y
            - luci-app-firewall: Y
            - luci-app-ntpc: Y
            - luci-app-qos: Y
4. Run `make world`