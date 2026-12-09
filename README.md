# Omna plugins

Claude plugins for the Omna Search team.

## Install (once)
In Claude, open **Customize > Plugins** (or the Plugins page), choose **Add > Add marketplace**, enter `kv-omna/stardex-maintenance`, leave **Sync automatically** on, and click **Sync**. Then install **stardex-maintenance**.

## Update
With **Sync automatically** on, updates arrive on their own whenever this repo changes. If you turned it off, open the Plugins page and click **Update** on the omna-plugins marketplace. In Claude Code: `/plugin marketplace update omna-plugins`.

## Plugins
- **stardex-maintenance**: weekly Stardex hygiene for Omna. See [its README](plugins/stardex-maintenance/README.md).
