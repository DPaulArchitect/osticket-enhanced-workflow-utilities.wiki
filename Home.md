# osTicket Add-On: Enhanced Workflow Utilities - Wiki

This page provides detailed information about the "Enhanced Workflow Utilities" add-on for the open-source PHP helpdesk system, osTicket.

## Overview

The **Enhanced Workflow Utilities** add-on introduces two key features designed to improve agent efficiency and streamline ticket management within your osTicket platform:

1.  **Canned Responses for Internal Actions:** Extends the use of canned responses to internal notes, ticket assignments, and transfer requests.
2.  **"Mark Answered" Filter Action:** Enables the creation of filters that automatically mark new tickets as "Answered" based on defined criteria.

This add-on is designed for simple installation via file replacement and has been tested for compatibility with the entire v1.18 series of osTicket.

## Features in Detail

### 1. Canned Responses for Internal Actions

This feature enhances internal communication by allowing agents to utilize pre-defined canned messages in various internal actions:

* **Adding Internal Notes:** When adding private notes to a ticket, agents can now select from their existing canned responses. This is useful for quickly adding standard updates, reminders, or internal instructions without having to type them out each time.

    * **Use Cases:**
        * Adding a standard "Follow-up scheduled" note.
        * Including a template for documenting troubleshooting steps.
        * Providing a consistent format for internal updates.

* **Assigning Tickets:** When assigning a ticket to another agent or department, you can now include a canned message as part of the assignment notification. This allows you to provide context, specific instructions, or relevant background information to the assignee directly within the assignment process.

    * **Use Cases:**
        * Including a brief summary of the issue for the assignee.
        * Specifying any urgent actions required.
        * Directing the assignee to specific internal resources.

* **Transferring Tickets:** Similar to ticket assignments, when transferring a ticket to a different department, you can attach a canned message to provide the receiving department with necessary context or details about the issue.

    * **Use Cases:**
        * Explaining the reason for the transfer.
        * Highlighting any steps already taken.
        * Providing contact information for the initial handling agent.

**Benefits:**

* **Time Savings:** Reduces the time agents spend typing repetitive internal messages.
* **Consistency:** Ensures consistent and standardized internal communication.
* **Clarity:** Provides clearer context and instructions during internal actions.

### 2. "Mark Answered" Filter Action

The "Mark Answered" filter action introduces a new level of automation to your ticket workflow. When creating or editing ticket filters, you can now select "Mark Answered" as an action. Any incoming tickets that match the filter criteria will be automatically moved to the "Answered" status upon creation.

**Configuration:**

When creating a new filter or editing an existing one in your osTicket admin panel, you will find the "Mark Answered" option within the "Filter Actions" section. You can combine this action with various filter rules to target specific types of incoming tickets.

**Use Cases:**

* **Handling Automated Responses:** If your system generates automated responses for certain types of inquiries (e.g., auto-replies for specific form submissions), you can create a filter to automatically mark these tickets as answered, preventing them from cluttering your open queue.
* **Processing Known Issues:** For recurring issues with established solutions that can be communicated immediately, you can create filters to automatically mark these as answered and potentially trigger an auto-response (if configured separately).
* **Prioritizing Important Tickets:** By creating filters that *don't* match less critical or easily resolved inquiries and then using the "Mark Answered" action for those that *do* match, you can effectively prioritize your "Open" queue for more urgent matters.

**Important Considerations:**

* Use this feature judiciously. Ensure your filter rules are accurate to avoid incorrectly marking tickets as answered.
* Consider whether an auto-response should also be configured in conjunction with this action to inform the ticket creator that their inquiry has been addressed.

**Benefits:**

* **Improved Queue Management:** Keeps the "Open" queue focused on tickets requiring immediate attention.
* **Automation:** Automates the handling of routine or easily resolved inquiries.
* **Enhanced Prioritization:** Allows agents to focus on more critical and complex issues.

## Installation Guide

**Warning:** Before proceeding, **always create a full backup of your osTicket installation** (files and database).

This add-on is installed by replacing existing osTicket files. Follow these steps carefully:

1.  **Download the Add-On/MOD package.**
2.  **Extract the contents of the downloaded archive.** The extracted files will likely be organized in a directory structure that mirrors your osTicket installation.
3.  **Locate your osTicket installation directory on your server.**
4.  **Carefully navigate to the corresponding directories within your osTicket installation based on the file paths in the extracted Add-On/MOD package.**
5.  **Replace the existing osTicket files with the files provided in the Add-On/MOD package.** Ensure you are replacing the correct files in the correct locations.
6.  **Clear your osTicket cache.** This is crucial for the changes to take effect. You can usually do this via the osTicket Admin Panel (if available) or by manually deleting the contents of the `cache` directory within your osTicket installation.
7.  **Verify File Permissions:** Ensure that the file permissions for the newly replaced files are consistent with the rest of your osTicket installation.

**Note:** Specific file paths will depend on the structure of the Add-On/MOD package. Please refer to any specific instructions included within the package.

## Compatibility

This add-on has been tested and confirmed to be compatible with the following osTicket versions:

* v1.18.0
* v1.18.1
* v1.18.2

Compatibility with future minor releases within the v1.18 series is likely but not explicitly guaranteed.

## Support and Issues

If you encounter any issues, have questions, or would like to provide feedback, please [**Insert your preferred contact method here, e.g., open an issue on this repository via https://github.com/DPaulArchitect/osticket-enhanced-workflow-utilities.

## Contributing

If you like this update and want more or have requests please to get in touch and make a donation. 

Thank you for using the Enhanced Workflow Utilities for osTicket!
