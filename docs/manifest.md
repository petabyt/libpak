# Targets

A manifest can specify multiple targets. A target represents a company or group/line of products with similar protocol behavior.

A target has:
- Company name
- Setup options
- Discovery filters

- Manifests with the same company name can co-exist if the device type is different. (eg for Sony Cameras and Headphones)
- Manifests with the same company name and same device type can also co-exist, if the client implements a UI that groups them and allows switching.

## Setup options

Setup options can be used for specifying different protocol transports and behaviors that may not be able to be determined from discovery alone.

For example, Fujifilm cameras have several have several modes that the client can request before pairing through WiFi, such as 'selecting images on camera'
and 'selecting images on phone'.

This is also useful for platforms that can't request WiFi or Bluetooth scans. Most platforms like browsers or Android require a system-level prompt to choose a
WiFi access point or Bluetooth advertisement rather. A filter is typically passed to these prompts.

## Filters

libpak filters are a passive device discovery system that allow finding compatible devices without loading every module. A module is only loaded once a
device has been found and a target has been found that matches one of its filters.

- Bluetooth Advertisement Filter
  - Manufacturer Data (and mask)
  - Service UUID
- WiFi Filter
  - Access point regular expression
  - Password
  - Security type
- USB Filter
  - PID
  - VID
  - Class

Most of the fields in filters are optional.

## Connect flow

Most of the time, connecting to a device will look like this:

**Standard flow:**
1. User searches for device name
2. Clicks on setup option (if there are any)
  - If there aren't any, find and connect to devices that match manifest filters in this order: Bluetooth -> WiFi -> USB -> Internet
3. Module loads
4. `on_try_connect_bluetooth`, `on_try_connect_wifi`, or `on_try_connect_usb` is fired depending on transport

**Saved device flow:**
Note: A device can be saved by the module (in case a token or key needs to be registered in auxdata), but can also be manually saved by the UI (with NULL auxdata). See `PakSavedDevice`
1. User clicks on saved device
2. Since setup option or transport is saved, module is loaded and `onTry` method is fired
