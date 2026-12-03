# System 1 — Array - Online TechnoHub System

**DSA:** Array (fixed-size or dynamic array as primary product/inventory container)  
**Folder:** `Array - Online TechnoHub System\`  
**Source:** Image 3 (hand-drawn sketch)

---

## Purpose

An online storefront for TechnoHub gadgets. Customers browse products, add items to a cart, choose payment (Cash or GCash), and receive a receipt with total. Admin manages the product cart/inventory.

---

## Actors

- **Customer** — browses products, adds to cart, checks out, views receipt.
- **Admin** — adds items to cart/inventory, calculates totals, manages payment modes.

---

## Data Model (Models)

```
Product
  - Id: int
  - Name: string
  - Price: decimal
  - Stock: int

CartItem
  - ProductId: int
  - Quantity: int

Order / Receipt
  - Items: CartItem[]
  - Total: decimal
  - PaymentMode: "Cash" | "GCash"
  - CustomerName: string
  - CustomerContact: string
  - CustomerAddress: string
```

**Array usage:** Products stored in an array (or resizable array/List). Cart stored as an array of CartItem.

---

## Services (Logic)

- `ProductService` — add/remove/list products (array-backed).
- `CartService` — add item to cart, remove item, compute subtotal.
- `PaymentService` — apply payment mode, compute total, generate receipt.
- `ReceiptService` — format and print receipt details.

---

## Entry Point (Thin)

`Program.cs` — wires services together, shows menu, reads input, calls services. No business logic here.

---

## Key Screens / Flows (from sketch)

1. **Admin: Manage Cart**
   - Add item → Calculate → Mode of payment → Payment (Cash/GCash) → Total → Details & Receipt
2. **Customer flow**
   - Name / CN / Address input
   - Cart → Summary → Receipt

---

## Constraints & Edge Cases

- Product array bounds: cannot add beyond capacity (or use dynamic resizing).
- Invalid quantity (negative, zero, non-numeric).
- Insufficient stock for requested quantity.
- Empty cart at checkout.
- Unknown payment mode.

---

## Trade-offs Considered

| Approach | Gain | Give Up | Verdict |
|----------|------|---------|---------|
| Fixed-size array | Simple, teaches array bounds | Limited product count | ✅ Chosen for learning value |
| `List<T>` (dynamic array) | No capacity limit | Hides array resizing mechanics | Alternative if student wants |
| Database persistence | Data survives restart | Adds SQL complexity (out of scope v1) | Deferred |

**Chosen:** Fixed/resizable array in-memory. Simple, matches DSA learning goal.

---

## Approval Needed

Confirm: Is the product/cart scope correct? Any stretch features (search, categories, user accounts)?
