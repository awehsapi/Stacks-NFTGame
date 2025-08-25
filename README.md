

# Stacks-NFT-Play : ClarityGame Assets

## Overview

**ClarityGame Assets** is a smart contract built in **Clarity** for managing game items, player progression, and marketplace listings in a decentralized game economy. It provides a secure and extensible way to mint, transfer, and track game items, along with player leveling mechanics.

This contract is designed with **batch operations**, **metadata validation**, and **admin-only controls** to ensure scalability and maintain a healthy ecosystem for both game developers and players.

---

## ✨ Features

* **Item Creation**

  * Admins can mint single or multiple game items.
  * Metadata validation ensures consistent item URIs.
  * Support for marking items as **tradable** or **non-tradable**.

* **Item Transfers**

  * Players can transfer owned items if tradable.
  * Batch transfers allow for efficient multi-item distribution.
  * Ownership tracking via `game-items` map.

* **Player Progression**

  * Each character (principal) can track **experience** and **level**.
  * Enforces maximum values for balance and fairness.

* **Marketplace Integration**

  * Items can be listed for sale.
  * Listings store seller, price, and timestamp for transparent trading.

* **Batch Operations**

  * Admins can batch-mint items.
  * Users can batch-transfer items.
  * Built-in safeguards to limit operation sizes (`max-batch-operation-size`).

* **Safety & Validation**

  * Errors for **resource not found**, **permission denied**, **invalid parameters**, and **pricing issues**.
  * Metadata length checks prevent abuse.
  * Ownership and tradability conditions enforced on transfers.

---

## 🗂 Data Structures

### Game Items

```clarity
{ item-id: uint } => { owner: principal, item-uri: (string-utf8 256), can-trade: bool }
```

### Marketplace Listings

```clarity
{ item-id: uint } => { seller: principal, price: uint, listing-timestamp: uint }
```

### Character Progression

```clarity
{ character: principal } => { experience: uint, level: uint }
```

### Item Market Values

```clarity
{ item-id: uint } => { price: uint }
```

---

## ⚙️ Public Functions

### **Item Management**

* `create-item (item-uri string, can-trade bool)` → Create single item.
* `batch-create-items (uris list, flags list)` → Create multiple items in one transaction.
* `get-item-details (item-id uint)` → Fetch item details.
* `get-total-items` → Returns total items created.

### **Transfers**

* `transfer-item (item-id uint, recipient principal)` → Transfer ownership of a tradable item.
* `batch-transfer-items (item-ids list, recipients list)` → Transfer multiple items at once.

### **Marketplace**

* `get-marketplace-listing (item-id uint)` → Fetch listing details.

### **Player Progression**

* `get-character-progression (character principal)` → Get level and experience.

---

## 🚨 Error Codes

* `err-admin-only (u100)` → Action restricted to admin.
* `err-resource-not-found (u101)` → Item or resource does not exist.
* `err-permission-denied (u102)` → Unauthorized transfer attempt.
* `err-invalid-parameters (u103)` → Invalid inputs or parameter mismatch.
* `err-pricing-error (u104)` → Incorrect or missing pricing information.

---

## 🛡 Security Considerations

* **Admin-only item minting** ensures fair control of supply.
* **Tradable flag** prevents transfer of restricted items.
* **Batch size limits** protect against excessive computation costs.
* **Validation functions** enforce integrity for all storage operations.

---

## 🚀 Example Usage

1. **Admin mints items**

```clarity
(contract-call? .game batch-create-items 
  (list "ipfs://sword" "ipfs://shield") 
  (list true false))
```

2. **Player transfers item**

```clarity
(contract-call? .game transfer-item u1 'SP2C2...PLAYER)
```

3. **Fetch progression**

```clarity
(contract-call? .game get-character-progression 'SP2C2...PLAYER)
```

---
