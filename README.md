
# CPS 310 ICA08: DevOps Fundamentals

## Project Description

This project is a Python-based support-ticket reporting application. It reads support-ticket information from a text file, displays ticket details, and generates a summary showing the total number of tickets, open tickets, and high-priority tickets.

The purpose of this project is to demonstrate DevOps fundamentals, including reproducible environments, dependency management, configuration, automated testing, verification, and release readiness.

## Requirements

Before setting up the project, make sure you have:

Python 3.12 or newer
Git
pip (Python package installer)
Project dependencies listed in requirements.txt
Setup Instructions

1. Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

cd CPS310-ICA08-DevOps

Replace YOUR_GITHUB_REPOSITORY_URL with your actual GitHub repository URL.

## Create a Virtual Environment

Windows:

python -m venv .venv

macOS:

python3 -m venv .venv

## Activate the Virtual Environment

Windows:

.\.venv\Scripts\Activate.ps1

macOS:

source .venv/bin/activate

## Install Dependencies

python -m pip install -r requirements.txt

The requirements.txt file contains the Python packages needed to run the application and its tests.

Configuration

Project settings are stored in config.json instead of being hardcoded throughout the Python program.

The configuration file contains three settings:

data_file: Specifies the name of the file containing the support tickets (tickets.txt).
report_title: Specifies the title displayed at the top of the report (Support Ticket Summary).
high_priority_threshold: Specifies the minimum priority level for a ticket to be counted as high priority (4).
The application loads these settings using the load_config() function.

## Running the Program

To run the support-ticket reporting application, execute:

python release_audit.py

The program reads the ticket information and displays a report containing ticket details and a summary of ticket counts.

## Running the Tests

To run the complete automated test suite with verbose output, execute:

python -m pytest -v

The tests verify the application’s functionality, including ticket loading, ticket counting, summary generation, and configuration loading.

All tests should pass before the project is considered ready.

Running the Verification Script

On Windows, run the verification script using:

.\verify.ps1

## The verification script automatically:

Runs the complete pytest test suite.
Checks whether requirements.txt exists.
Checks whether config.json exists.
Displays the current Git status using git status –short.
The script helps identify missing files and other project issues before release.

## Release-Readiness Statement

This project is more reproducible and release-ready than the original starter project because its dependencies are documented in requirements.txt, its settings are stored separately in config.json, and its program behavior is verified through automated tests.

The completed verification script provides repeatable checks, while the expanded README explains how another developer can clone the repository, recreate the Python environment, install dependencies, run the program, and execute the tests.

These improvements reduce setup guesswork and make the project easier to reproduce, verify, maintain, and release.


# Release Audit

Small Python program for displaying support-ticket information.

## Run

```text
python release_audit.py
```


