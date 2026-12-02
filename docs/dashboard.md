# Dashboard

After connecting, the client will always switch to the dashboard screen. The dashboard shows a basic overview of the device, typically in this order:
- Overview
  - Device name, battery, firmware version, etc
- List of registered storage devices
- Dashboard widgets

## Screen navigation

```mermaid
flowchart TD
    CONNECT["CONNECT"]
    CONNECT_SECONDARY["CONNECT_SECONDARY"]
    DASHBOARD["DASHBOARD"]
    LIVE_FEED["LIVE_FEED"]
    FILE_GALLERY["FILE_GALLERY"]
    FILE_VIEWER["FILE_VIEWER"]
    LIVIEW["LIVIEW"]
    INTERVALOMETER["INTERVALOMETER"]

    CONNECT --> DASHBOARD
    DASHBOARD -->|pak_rt_add_wifi_connection| CONNECT_SECONDARY
    DASHBOARD --> LIVE_FEED
    DASHBOARD --> FILE_GALLERY
    DASHBOARD --> LIVIEW
    DASHBOARD --> INTERVALOMETER
    FILE_GALLERY --> FILE_VIEWER

    classDef default fill:#2d2d2d,stroke:#666,color:#eee,rx:8,ry:8
```
