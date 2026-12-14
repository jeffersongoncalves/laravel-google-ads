# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v1.0.1 - 2026-12-14

### What's changed

- Default to Google Ads API **v26** (was v19, which Google has sunset) by @itallstartedwithaidea in #14. v26 is supported until November 2027.

### Upgrading

If your `.env` pins `GOOGLE_ADS_API_VERSION=v19`, requests fail: v19 no longer exists. Remove the variable to use the new default, or set it to `v26`.

## v1.0.0 - 2026-09-07

Initial release: GoogleAdsClient for Laravel — GAQL search, account info, campaigns (list/performance/pause/enable), ad groups and keywords performance, and budget updates.

## Unreleased
