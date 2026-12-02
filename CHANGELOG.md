# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 02 December 2026
### Changed
- Added the `loki-checkout-category-country` Composer keyword to identify the module as a country extension.

### Fixed
- Austrian shipping and billing addresses now use the same “Postcode” label.
- In Austrian German (`de_AT`), “Postcode” and “State” now appear as “Postleitzahl” and “Bundesland”.

## [1.0.0] - 02 June 2026
### Added
- Initial release: Austrian field labels for street, house number, addition, postcode and state in the shipping and billing address
- Austrian 4-digit postcode placeholder and input mask
- `austria` grid layout for country AT
- German (de_AT) translations
- PHP 8.5 support

### Changed
- Use the address-specific and country-specific layout handles for shipping and billing address

### Removed
- PHP 8.1 support
