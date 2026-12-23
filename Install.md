You need to be an administrator of the Moodle site, which must run **Moodle 5.0 or later**.

## Upload the ZIP file

1. Download `block_sitastic_news-….zip` from the [latest release](https://github.com/mussaab/moodle-block_sitastic_news/releases/latest). Do not unzip it.
2. In Moodle, open **Site administration > Plugins > Install plugins**.
3. Drop the ZIP file in the box and select **Install plugin from the ZIP file**.
4. Follow the steps on screen until Moodle says the upgrade is complete.

> [!TIP]
> To update later, do the same with the newer ZIP file. Your blocks keep their settings.

<details>
<summary><b>Install from the command line instead</b></summary>

Unzip the file so the block is in `blocks/sitastic_news` (from Moodle 5.1 on: `public/blocks/sitastic_news`), then run this from the Moodle folder:

```
php admin/cli/upgrade.php
```

</details>

## Moving from Latest News

This plugin was called **Latest News** before. It has a new name inside Moodle, so Moodle treats it as a new plugin. Install it, add the block again where you need it, then uninstall the old **Latest News** plugin.

---

← [Home](https://github.com/mussaab/moodle-block_sitastic_news/wiki/Home) &nbsp;·&nbsp; [Add your first block](https://github.com/mussaab/moodle-block_sitastic_news/wiki/Add-your-first-block) →
