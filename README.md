# Fill-up Fuel Distribution System

> An allocation-based fuel queue management app for customers and fuel station owners — built with Android and a C# REST API.

![Platform](https://img.shields.io/badge/platform-Android-green) ![Backend](https://img.shields.io/badge/backend-C%23%20.NET-blue) ![Database](https://img.shields.io/badge/database-MongoDB-brightgreen) ![Hosting](https://img.shields.io/badge/hosted-Heroku-purple)

---

## Why This App Matters

Fuel shortages create chaos — endless physical queues, wasted hours, and unfair distribution where some people fill up multiple times while others leave empty-handed. This app was built to fix exactly that.

- **No more blind queuing** — customers check fuel availability and wait times before leaving home
- **Fair distribution** — a QR-based quota system ensures every registered user gets a fair, capped allocation
- **Prevents hoarding** — each vehicle's fuel limit is enforced digitally, stopping repeat fill-ups during scarcity
- **Transparency for all** — station owners manage stock in real time; customers see honest, live data
- **Less congestion** — digital queue management reduces physical crowding at stations

---

## Features

### Customer
- Register & sign in
- Search nearby fuel stations
- Check real-time fuel availability
- View queue position and estimated wait time
- **QR code generation** — receive a unique QR code tied to your fuel quota after joining a queue

### Shed Owner
- Register & sign in
- Manage station and fuel stock details
- Monitor and manage customer queues
- **QR code scanner** — scan a customer's QR code at the pump to verify identity and enforce their fuel limit

### QR-Based Quota System
Each registered customer is assigned a **fuel quota per allocation cycle**. When a customer joins a queue:
1. The app generates a **unique QR code** encoding their ID and approved fuel limit.
2. The station owner **scans the QR code** at the pump to authenticate the customer.
3. The system **validates the quota** — if the limit is reached or the code is already used, the transaction is blocked.
4. Once dispensed, the quota is **marked as consumed** until the next cycle resets.

This prevents double-dipping and ensures scarce fuel reaches as many people as possible.

---

## Tech Stack

| Layer    | Technology                    |
|----------|-------------------------------|
| Client   | Android (Java)                |
| Server   | C# (.NET), deployed on Heroku |
| Database | MongoDB · SQLite (local)      |

## Project Structure

```
Fill-up-Fuel-Distribution-System/
├── FuelQueManagement-Client/   # Android app
└── FuelQueManagement-Service/  # C# REST API
```

## Screenshots

<p>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/dcbfa306-b7d9-424b-b837-1db2702adcdc" width="180"/>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/3db4b7c1-1f92-4fa4-8ed2-1d05b9ba84eb" width="180"/>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/005384ff-fda7-45d6-a0d6-a108fe5bdd3e" width="180"/>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/6dd4f794-f59e-4b7a-86c5-d061c11a705c" width="180"/>
</p>
<p>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/a9c6b9d8-4cf3-42c6-911f-5f0eefb775f9" width="180"/>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/54b71334-b28b-441b-b62f-04bd120e1164" width="180"/>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/253d5817-a98a-453b-9eb9-63c8b800239a" width="180"/>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/63998e7d-2247-4771-a45a-8342f8da89fc" width="180"/>
</p>
<p>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/a09118cd-7b1a-4ef2-a4bb-affec9c142a3" width="180"/>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/af6a9e59-033d-406b-aa89-48d1f6325036" width="180"/>
  <img src="https://github.com/Isira-Uditha/FuelQueueManagement/assets/61306132/3d954a12-cdbf-447e-b4c6-03a452187d43" width="180"/>
</p>
