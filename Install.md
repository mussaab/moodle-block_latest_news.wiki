# 📦 Install

You need to be an administrator of the Moodle site, which must run **Moodle 5.0 or later**.

## Upload the ZIP file

1. Download `block_latest_news-….zip` from the [latest release](https://github.com/mussaab/moodle-block_latest_news/releases/latest). Do not unzip it.
2. In Moodle, open **Site administration > Plugins > Install plugins**.
3. Drop the ZIP file in the box and select **Install plugin from the ZIP file**.
4. Follow the steps on screen until Moodle says the upgrade is complete.

> [!TIP]
> To update later, do the same with the newer ZIP file. Your blocks keep their settings.

<details>
<summary><b>Install from the command line instead</b></summary>

Unzip the file so the block is in `blocks/latest_news` (from Moodle 5.1 on: `public/blocks/latest_news`), then run this from the Moodle folder:

```
php admin/cli/upgrade.php
```

</details>

---

← [Home](https://github.com/mussaab/moodle-block_latest_news/wiki/Home) &nbsp;·&nbsp; [Add your first block](https://github.com/mussaab/moodle-block_latest_news/wiki/Add-your-first-block) →
