# Mirasvit Profiler for Magento 2 (archived free module, 1.x)

> **This repository is archived and no longer maintained.**
> It holds the old free `mirasvit/module-profiler` package. Its last release was 1.0.8 in October 2020. It doesn't support current Magento and PHP versions and receives no security fixes, so we don't recommend installing it on a live store.
>
> There is no replacement Mirasvit product for this module.

## Still running this module?

This was a development tool. Its profile pages are served from the storefront at `/profiler/` and show recorded request data, so don't keep it on a store that is reachable from the internet. To remove it:

```
php bin/magento mirasvit:profiler:disable
php bin/magento module:disable Mirasvit_Profiler
composer remove mirasvit/module-profiler
php bin/magento setup:upgrade
rm -rf var/profiler
```

If you added `SetEnv MAGE_PROFILER ...` to `.htaccess` or your server config for this module, remove that line as well.

## About this repository

- Package: `mirasvit/module-profiler` (marked as abandoned on [Packagist](https://packagist.org/packages/mirasvit/module-profiler))
- Last release: 1.0.8, October 2020 ([changelog](CHANGELOG.md))
- License: OSL-3.0 (applies to the code in this repository only)
- The demo store and issue tracker of this module are no longer maintained.
