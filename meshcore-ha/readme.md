# Meshcore-HA Simplified Guide

1) Install Meshcore-HA

2) Attach MeshCore companion flashed as `Companion USB` to HA

3) Connect to the device via Meshcore-HA app using instructions [here](https://meshcore-dev.github.io/meshcore-ha/docs/ha/installation#configuration)

Note: Personal advice is to use `/dev/serial/by-id/` path, as that will survive a reboot with multiple devices attached to HA.

![image1](images/image1.png)

4) Create a new dashboard and add `Managing Contacts via UI` card, available [here](https://meshcore-dev.github.io/meshcore-ha/docs/ha/contacts#managing-contacts-via-ui)

![image2](images/image2.png)

5) In the `Discovered` dropdown menu - find repeater of interest (if it is not there - you might need to await for its advertisement to be heard) and click `Add`

![image3](images/image3.png)

6) Under Meshcore device settings click `Configure` -> `Add Repeater station`

![image4](images/image4.png)

7) Choose repeater, enter its administrator password, click `telemetry_enabled` and `Submit`

![image5](images/image5.png)