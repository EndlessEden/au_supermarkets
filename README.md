<div align="center">

# Australian Supermarkets for Home Assistant
_Seamlessly integrate Coles and Woolworths order tracking into your smart home._

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg?style=for-the-badge)](https://github.com/hacs/integration)
[![platform](https://img.shields.io/badge/platform-Home_Assistant-black.svg?style=for-the-badge)](https://homeassistant.org)
[![License: GPL v3](https://img.shields.io/badge/license-GPL3-green.svg?style=for-the-badge)](https://www.gnu.org/licenses/gpl-3.0)

---

[Purpose](#-purpose) • [Key Features](#-key-features) • [Structure](#-directory-structure) • [Roadmap](#-future-plans)

</div>

## 🎯 Purpose
The **Australian Supermarkets** integration bridges the gap between your grocery accounts and your dashboard. By transforming real-time shopping data into Home Assistant entities, it enables advanced household management:

* 🤖 **Automations:** Trigger notifications when a delivery window opens or when a pickup is ready.
* 📊 **Entity Monitoring:** Keep track of active orders and historical grocery data.
* 🗣️ **Voice Tasks:** Query your next delivery time via Assist, Alexa, or Google Home.

## ✨ Key Features
* **Real-time Tracking:** Monitor "Active," "Completed," and "Cancelled" orders.
* **Logistics Sensors:** Dedicated entities for Delivery Windows and Pickup Slots.
* **Multi-Store Support:** Unified logic for both Coles and Woolworths.
* **Secure Authentication:** Full support for 2FA (Two-Factor Authentication) via the HASS UI.

---

## 📂 Directory Structure
The repository is designed with a modular architecture, allowing for easy expansion of supermarket providers.

```text
custom_components/au_supermarkets/
├── stores/
│   ├── coles.yaml            # Coles-specific API endpoint definitions
│   └── woolworths.yaml       # Woolworths-specific API endpoint definitions
├── __init__.py               # Core integration setup & Data Coordinator
├── api.py                    # Base API logic & Abstract Classes
├── binary_sensor.py          # State-based entities (Order Active/Complete)
├── config_flow.py            # User-friendly UI configuration & 2FA
├── const.py                  # Global constants & store identifiers
├── manifest.json             # Integration metadata & requirements
└── sensor.py                 # Quantitative entities (Time, Counts, Slots)
```

---

🚀 Future Plans

This project is under active development. The following features are planned for upcoming releases:

    [ ] Monitor product sales: Track price drops on frequently purchased items.

    [ ] Create/view/edit wishlists: Manage shopping lists directly in the HASS UI.

    [ ] Grocy cross integration: Sync purchased items to your inventory.

    [ ] "Add to cart" hyperlinks: Dynamic links for use in automations and notifications.

<div align="center"> <sub>Developed for the Australian Home Assistant Community. Not affiliated with Coles or Woolworths.</sub> </div>
