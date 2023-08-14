Prerequistes:
1. A local WordPress development environment. [Local by Flywheel](https://localwp.com/) is a good option.
1. [npm installed](https://docs.npmjs.com/cli/v7/configuring-npm/install) and ready to run globally.
1. [composer installed](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos) and ready to run globally.
1. (optional) phpcs running the [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards)

To start developing for Kadence Blocks:
1. Clone this repository into your site's wp-content/plugins directory
1. Navigate in to the repository folder
1. Run `composer install`
1. Run `npm install`
1. Run `npm run start` (js and style files will now be watched / updated on edits)
1. Make sure the plugin is activated from your site's wp admin dashboard.

Pointers:
* Blocks
  * Gutenberg registration, edit and save files are found in `src/blocks`
  * Frontend files are found in `includes/blocks`
  * `@kadence` package files can be found in `src/packages`. Caution! These can be in submodules.
* Misc styles and scripts are found in `src/assets`
 