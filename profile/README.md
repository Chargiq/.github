<p align="center">
  <img src="banner.svg" alt="Chargiq: your home EV charger, in your pocket. The companion app for Chhabi Electric Mobility chargers." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-E34F68?style=for-the-badge" alt="Status: in development">
  <img src="https://img.shields.io/badge/Android%20%7C%20iPhone-5A219C?style=for-the-badge" alt="Android and iPhone">
  <img src="https://img.shields.io/badge/Flutter-5A219C?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/OCPP-1.6J-5A219C?style=for-the-badge" alt="OCPP 1.6J">
</p>

Plug in, open the app, and see what your charger is doing. Chargiq lets EV owners control their home charger from their phone.

## What it does

<table>
  <tr>
    <td width="50%" valign="top"><h3>⚡ Charge your way</h3>Start and stop from your phone, or set charging to begin later.</td>
    <td width="50%" valign="top"><h3>📊 See every session</h3>Follow charging live and look back at past sessions.</td>
  </tr>
  <tr>
    <td valign="top"><h3>🔔 Know what's happening</h3>Get an alert when charging finishes or something goes wrong.</td>
    <td valign="top"><h3>👨‍👩‍👧 Share with family</h3>Invite people to your charger and manage its RFID cards.</td>
  </tr>
</table>

<sub>Charging later, sharing and RFID cards need the internet connection.</sub>

## How it connects

```mermaid
flowchart LR
    app["📱 Chargiq app"]
    server["☁️ Chargiq server"]
    charger["🔌 EV charger"]
    app -->|"At home: Wi-Fi"| charger
    app -->|"Away: internet"| server
    server -->|"OCPP 1.6J"| charger
```

## Where we are

Chargiq is in development and not yet released. Our code repositories are private.
