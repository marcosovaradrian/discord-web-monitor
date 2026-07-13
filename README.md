# Discord Web Monitoring Bot

## Overview

This project is a Python application that periodically monitors data from a website, detects relevant changes, and automatically sends notifications to a Discord channel.

The application uses Selenium and Undetected ChromeDriver to retrieve dynamically loaded content, processes the collected data, and compares consecutive results to identify significant changes based on configurable thresholds.

## Features

- Automated website monitoring
- Dynamic data extraction using Selenium
- Detection of relevant changes between monitoring intervals
- Automatic Discord notifications
- Configurable detection thresholds
- Asynchronous execution with `asyncio`
- Exception handling for improved reliability

## Technologies

- Python
- Selenium
- Undetected ChromeDriver
- Discord API (`discord.py`)
- asyncio

## How It Works

1. Opens the target website using Selenium.
2. Collects and processes the required data.
3. Compares the latest data with previous results.
4. Detects significant changes based on predefined rules.
5. Sends formatted notifications to a Discord channel.
6. Repeats the process automatically at a configurable interval.

## Disclaimer

This project was developed for educational purposes to explore web automation, data processing, asynchronous programming, and Discord API integration.
