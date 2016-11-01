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
            - luci-admin-full: <*>
            - luci-app-ddns: <*>
            - luci-app-firewall: <*>
            - luci-app-ntpc: <*>
            - luci-app-qos: <*>
4. Run `make world`