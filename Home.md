Welcome to the zabbix-wallboard wiki!
# Zabbix Wallboard

A secure, modern dashboard for displaying Zabbix monitoring alerts in a wallboard/TV display format.

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
  - [Environment Variables](#environment-variables)
  - [Apache Setup](#apache-setup)
  - [Nginx Setup](#nginx-setup)
  - [Using .env File](#using-env-file)
- [Security Features](#security-features)
- [Usage](#usage)
- [Changelog](#changelog)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Features

- **Real-time Monitoring**: Display active Zabbix triggers in a clean, tile-based interface
- **Severity-based Filtering**: Filter alerts by severity level (0-5)
- **Host Group Filtering**: View alerts for specific host groups or all groups
- **Acknowledgement Support**: Acknowledge alerts directly from the wallboard
- **Maintenance Awareness**: Visual indicators for hosts in maintenance mode
- **Auto-refresh**: Configurable automatic page refresh
- **Responsive Design**: Adapts to different screen sizes
- **Lunch Reminder**: Optional fun feature for office displays
- **Secure Authentication**: User login with encrypted credential storage
- **CSRF Protection**: Protection against cross-site request forgery attacks
- **XSS Prevention**: All output is properly escaped
- **Reverse Proxy Support**: Works behind reverse proxies with custom paths

## Requirements

- **PHP**: 8.2 or higher (due to the usage of the match() function)
- **PHP Extensions**:
  - curl
  - json
  - openssl
  - session
- **Web Server**: Apache 2.4+ or Nginx 1.18+
- **Zabbix**: 6.4 or higher (API access required)
- **Composer** (optional, for .env file support)
