# CodeIgniter 3.1.13 - PHP 8.2 / 8.3 Compatible System Folder

This repository contains a patched version of CodeIgniter 3 system folder
to support PHP 8.2+ and PHP 8.3.

## Changes

- Added #[AllowDynamicProperties] to:
  - CI_Controller
  - CI_Model
  - CI_Loader
  - CI_Router
  - CI_URI
  - CI_DB_driver

## Usage

Replace your existing `/system` folder with this one.

Compatible with:
- PHP 8.0
- PHP 8.1
- PHP 8.2
- PHP 8.3
