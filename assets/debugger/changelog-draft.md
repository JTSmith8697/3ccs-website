# 3CCS Signal Debugger changelog (draft)

Taken from the READ ME in each release zip. Dates are the dates of the zip files. Version numbers that are missing had no zip to compare, so their changes are listed under the next version that did.

## 0.12.3 (December 28, 2026)
- License terms are now included, in LICENSE.txt.
- No other change is described in the READ ME.

## 0.12.2 (December 28, 2026)
- Added a contact address for questions and feature requests: info@3ccs.tech.
- Shortened the READ ME's advice about testing on a bench system. No feature change is described.

## 0.12.1 (December 26, 2026)
- Health Check, job files, Signal Tests and Reset Program are now noted as having worked on an RMC4. No feature change is described.

## 0.12.0 (December 25, 2026)
- Added Health Check: one report of firmware, uptime, errors and offline IP table entries for every processor in a project. It changes nothing. VC-4 rooms are not checked.
- Added Export Job and Import Job: share a project, snippets and signal tests in one file. Saved logins in the file are encrypted with a password you choose.
- Added Signal Tests: press, set and check signals automatically, with a pass or fail result and a report.
- Added Reset Program: restarts the program in the connected slot, after asking first.

## 0.11.1 (December 25, 2026)
- Loading a touch panel project is now noted as having worked on a TSW-1070.
- The READ ME now says the app warns you when it can't save a copy of a panel's old project.

## 0.11.0 (December 25, 2026)
- Device Setup can route DM NVX streams.
- Device Setup can load projects and firmware on touch panels.

## 0.10.0 (December 25, 2026)
- Added Device Setup: settings and IP tables for DM NVX units and TSW-70 series touch screens, for one or several devices at once. It shows every change and asks before sending it.

## 0.9.0 (December 25, 2026)
- The app no longer uses Crestron Toolbox. The connection types that needed it were removed.
- 2-series processors are not supported.

## 0.8.0 (December 25, 2026)
- VC-4 rooms can be debugged without Crestron Toolbox.
- The first time you connect to a VC-4, the app shows the server's certificate and asks you to trust it before sending the token.

## 0.7.5 (December 25, 2026)
- Added snippets and macros to the Console: save commands, run several in order, record what you type, and import or export them.

## 0.7.1 (December 25, 2026)
- Tabs, and the Trace, Console and Files pages, can be moved into separate windows without disconnecting.

## 0.7.0 (December 25, 2026)
- Added Files: browse, download, upload, rename and delete files on the processor.
- Added Find Devices: lists Crestron devices on your network.
- Added Projects: keep a job's processors together, see what is in every slot, and load the right program into each one.

## 0.6.2 (December 25, 2026)
- The READ ME now says that loading a program asks first, and warns if the Program ID tag is different.

## 0.6.1 (December 25, 2026)
- Passwords and tokens can be saved with a connection. Windows encrypts them for your login on that PC only.

## 0.6.0 (December 25, 2026)
- Added saved connections.
- Added tabs, to debug several slots, processors or rooms at once.
- Added a signal filter.
- Added automatic logs of every connection.
- Added a processor console.
- Added Load Program to Processor.

## 0.5.0 (December 25, 2026)
- Added VC-4 rooms. In this version they still needed Crestron Toolbox.
- The READ ME now describes the "Wrong .sig" warning, which keeps changes locked until the matching file is opened.

## 0.4.1 (December 24, 2026)
- Added direct connections to 3- and 4-series processors over SSH, without Crestron Toolbox.
- The app asks you to trust a processor's identity the first time you connect.

## 0.3.1 (December 24, 2026)
- Earliest version with a zip to compare. It needed Crestron Toolbox.
- Downloads the .sig file from the processor, or lets you choose one.
- Monitors every signal and shows current values and live changes in the Trace.
- Sets signals. Changes stay locked until you tick "Allow changes", and lock again after any disconnect.
