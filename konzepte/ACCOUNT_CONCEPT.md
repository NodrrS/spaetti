# SpätiHelp account concept: Basis and Premium, one owner, one kiosk phone, one shared shopping list

Stand: 08.12.2026. Replaces the earlier version of this file, in which employees had nearly
the same rights as the owner. Updated the same day: two paid plans, Basis 10 € and Premium 20 €,
and the sub-account is the kiosk's work phone instead of personal employee phones.

## The idea

Each Späti has **one account**, run by **one owner** on their personal phone. With Premium
the owner adds **one sub-account: the kiosk's work phone**, which stays in the shop and is
used by whoever is working. Both phones work on the same stock and see who changed what.

The business side stays with the owner: what the shop pays for goods, the margins and the
sales figures. Employees do the daily work: selling, counting, receiving deliveries, and
writing down what needs to be bought.

```
Shop account
├── Owner         owner's personal phone   email + password   everything
└── Kiosk phone   work phone in the shop   invite code        daily work, no purchase prices,
                  (Premium only)                              no figures
```

A shop has at most two phones. One login belongs to exactly one shop.

In the rest of this document "employee" means the kiosk phone and whoever uses it.

## Plans

|                                              | Basis, 10 €/month | Premium, 20 €/month |
| -------------------------------------------- | :---------------: | :-----------------: |
| Owner account on the owner's phone           |         ✓         |          ✓          |
| Bestand, Zählen, Bestellung, Notizen, Labels |         ✓         |          ✓          |
| Einkaufsliste (for the owner alone)          |         ✓         |          ✓          |
| Purchase prices, Preise, Export and backup   |         ✓         |          ✓          |
| **Kiosk phone as sub-account**               |         –         |          ✓          |
| **Einkaufsliste shared live with the shop**  |         –         |          ✓          |
| **Auswertung (sales analytics)**             |         –         |          ✓          |

Premium is the plan for "the shop writes it down, the owner sees it in the supermarket".
Basis is the app for one person.

- Switching from Premium to Basis: the kiosk phone can still read but can no longer book,
  and its entry stays (same rule as today for seats above the limit). Nothing is deleted.
- Switching from Basis to Premium: the owner opens Team and invites the kiosk phone.
- The operator can still give a single shop a different limit (`member_limit_override`) or
  free Premium (`complimentary`).

### The situation this solves

The owner is at Metro or the supermarket. Until now the employee calls or sends a
WhatsApp: "we're out of ice, and cups". Or nobody remembers, and someone has to go a second
time. With the shared **Einkaufsliste**, the employee adds it in the app at the shop, and it
is on the owner's list straight away, with how much is left on the shelf. The owner ticks
items off while shopping, and the employee sees what is already bought.

## Who may do what

| Action                                                                  | Owner | Employee |
| ----------------------------------------------------------------------- | :---: | :------: |
| See stock, sales prices and deposit (Pfand)                             |   ✓   |    ✓     |
| Book sales and stock changes, count (Zählen)                            |   ✓   |    ✓     |
| Add products; edit name, barcode, category, unit, supplier, sales price |   ✓   |    ✓     |
| Set Meldebestand and Sollbestand                                        |   ✓   |    ✓     |
| **Einkaufsliste:** add, change, tick off, remove                        |   ✓   |    ✓     |
| Create orders, book deliveries, delete orders                           |   ✓   |    ✓     |
| Write notes                                                             |   ✓   |    ✓     |
| See who did what (activity, Verlauf)                                    |   ✓   |   ✓ ¹    |
| Print labels (sales price)                                              |   ✓   |    ✓     |
| **See or enter purchase prices (EK), margins, stock value (Warenwert)** |   ✓   |    –     |
| **Supplier offers and price comparison (Preise)**                       |   ✓   |    –     |
| **Auswertung (sales analytics)**                                        |   ✓   |    –     |
| **Export (Excel, CSV, JSON), import, restore a backup**                 |   ✓   |    –     |
| Delete products                                                         |   ✓   |    –     |
| Rename the shop, see the plan                                           |   ✓   |    –     |
| Invite and remove employees                                             |   ✓   |    –     |
| Delete all data, delete the shop                                        |   ✓   |    –     |
| Change own display name                                                 |   ✓   |    ✓     |
| Leave the team                                                          |   –   |    ✓     |

¹ Without euro amounts and without price changes. An employee sees "Ali hat Cola 0,5
geändert", but not that the purchase price went from 0,45 € to 0,52 €.

What counts as **owner-only data**:

- Purchase price per product (`purchasePrice`), and everything computed from it: margin,
  stock value at purchase price, order totals
- Supplier offers (`supplier_prices`) and the price comparison built on them
- Daily sales totals (`daily_stats`) and the Auswertung built on them
- File exports, because they contain all of the above

Sales price, deposit, stock levels and the booking history stay visible to employees. They
need them at the till and on the shelf.

## Owner-only means: the employee's phone never gets the data

Hiding a field on the screen is not enough. Today every member can read every table, and the
live updates (`activity`) carry complete product rows with purchase prices. Anyone who opens
the browser's developer tools on an employee phone could read them.

The rule for the backend is therefore: **the server filters by role, and the app shows what
arrives.** For an employee the field `purchasePrice` simply does not exist; the screen shows
nothing instead of "0,00 €". The UI may also hide things by role, but the protection comes
from the data never arriving.

### What changes on the server

Today the app reads `shops`, `members` and `activity` directly, and everything else only
through `shop_snapshot`. Writes go only through `apply_ops` and the team functions. This
makes the change contained.

**Reading the full state (`shop_snapshot`)**

- For employees: products without `purchasePrice`, `supplierPrices` empty, `daily` empty,
  order lines without `purchasePrice`.
- Remove the direct `select` on `products`, `supplier_prices`, `orders`, `daily_stats`,
  `movements`, `notes`, `suppliers` and the new `shopping_items` for `authenticated`. The app
  does not use it, and without it nobody can bypass the filter through the REST API.

**Live updates (`activity`, Realtime)**

- `activity.data` and `activity.summary` are written for everyone and contain no
  owner-only data.
- The owner-only part of the same change goes into a new table
  `activity_private (shop_id, seq, data, summary)`, readable only by the owner (RLS
  `is_owner`) and published to Realtime. `activity.has_private = true` marks rows that
  have such a part; the owner's phone merges both by `seq`.
- Changes that are entirely owner-only (`price.upsert`, `price.delete`, `daily.replace`)
  get a public row with `feed = false`, `data = null` and an empty summary. That keeps the
  sequence numbers gap-free for employees, so their phones do not keep reloading.

**Writing (`apply_ops`)**

- Rejected for employees with `owner_only`: `price.upsert`, `price.delete`,
  `product.delete`, `bulk.import`, `daily.replace`, `shop.rename` (the last two already are).
- `product.create` and `product.update` from an employee: the server **drops**
  `purchasePrice` instead of rejecting the whole change. A product an employee adds gets
  purchase price 0, and the owner sees "EK fehlt" on it.
- `order.create`: the server fills each line's `purchasePrice` from the product, because
  the employee's phone does not know it.
- `import_backup`, `reset_shop`, `delete_shop` and the invites are owner-only already.

**Exports** are built on the phone from local data. The export screen is owner-only; an
employee's phone would not have the prices anyway.

## Einkaufsliste (shared shopping list)

One live list per shop. Everyone can add and tick off; the owner sees changes as they happen.

### What an entry is

| Field           | Example                   | Notes                                                   |
| --------------- | ------------------------- | ------------------------------------------------------- |
| Product or text | "Cola 0,5" or "Eiswürfel" | Pick from the product list, or type anything free       |
| Quantity        | 2                         | Optional                                                |
| Unit            | Gebinde, Flaschen, Säcke  | For products: Gebinde or Stück like in Bestellung       |
| Still there     | "noch 3 da"               | Optional, products only; also books a count (see below) |
| Note            | "nur Zero, nicht normal"  | Optional, one line                                      |
| Added by, when  | Ali, 14:02                | Set by the server                                       |
| Status          | offen / erledigt          | Ticked by whom and when                                 |

No prices on the list. It is the same for owner and employee.

### How it works

1. **Employee at the shop** opens Einkauf → Einkaufsliste → "+". Types "Eis" and picks the
   product, or types free text for things that are not in the product list (cups,
   receipt rolls, cleaning stuff). Optionally enters how many are left; that books a count
   (`zaehlung`), so the stock in the app is right too.
2. **Owner's phone** shows it right away, with a short notice "Ali: Eiswürfel (2 Säcke) auf
   die Einkaufsliste". The Einkauf tab shows the number of open entries as a badge.
3. **Owner in the supermarket** ticks entries off. The employee's phone shows them ticked.
4. For an entry linked to a product, ticking off can also **book the quantity into stock**
   ("Gleich in den Bestand buchen", on by default). Free-text entries just get ticked.
5. Ticked entries move to "Erledigt" at the bottom and disappear after 24 hours, or
   straight away with "Erledigte entfernen".

Shortcut: "Vorschläge übernehmen" adds every product at or below its Meldebestand that is
not already on the list or on an open order.

### Working on it together

- Each entry is its own row, so two people adding at the same moment never overwrite each
  other. (With a shared note, the later save would win and one addition would be lost.)
- The same product can be on the list only once while open. A second "Cola 0,5" shows "steht
  schon drauf (Ali, 14:02)" and offers to change the quantity. Quantities are never added up
  automatically: two people noticing the same empty shelf would otherwise order twice.
- Ticking off counts once. If both tick the same entry, the second does nothing, and the
  stock is booked only once (same rule as "A delivery can only be booked once").
- Editing the same entry on two phones: the later change wins.
- Works offline like everything else; changes are sent when the phone is online again.

### Einkaufsliste and Bestellung

- **Bestellung** stays what it is: orders to a supplier that delivers (Getränkehändler,
  Großhandel), sent via WhatsApp, booked in on delivery.
- **Einkaufsliste** is for what someone goes out and buys.

Both live under one tab, **Einkauf**, with two sections. Today's "add a product to the order
suggestion" only exists on one phone for one session; the Einkaufsliste is where a shared,
lasting "this is needed" belongs.

### Backend for the list

- New table `shopping_items`: `shop_id`, `id`, `product_id` (null for free text), `name`,
  `quantity`, `unit_label`, `note`, `status` (`offen` | `erledigt`), `created_at`,
  `created_by`, `created_by_name`, `updated_at`, `updated_by_name`, `done_at`, `done_by`,
  `done_by_name`. Unique while open: `(shop_id, product_id) where status = 'offen' and
  product_id is not null`.
- New operations in `apply_ops`: `shopping.add`, `shopping.update`, `shopping.done` (first
  one wins; optionally books stock with reason `lieferung`, note "Einkauf"),
  `shopping.reopen`, `shopping.delete`, `shopping.clear_done`. "Still there" is sent as a
  separate `stock.set` with reason `zaehlung`.
- `shop_snapshot` returns `shoppingItems`: all open entries, and entries ticked in the
  last 24 hours. Activity data gets `upsert.shoppingItems` / `remove.shoppingItems`.
- Feed texts: "Ali hat Eiswürfel (2 Säcke) auf die Einkaufsliste gesetzt", "Mehmet hat
  Cola 0,5 abgehakt".

### Not part of this

- Push notifications while the app is closed. The list is current as soon as the owner
  opens the app (it syncs on opening). Web Push for installed PWAs is possible later.
- Prices paid in the supermarket. Could become an owner-only field later.
- Several lists (Metro, Edeka, …). One list; the note field covers "bei Metro".

## How people get in

**Owner**

1. Opens the app and chooses „Ich bin Inhaber“.
2. Registers with email and password, then enters the code from the email.
3. Names the shop. A forgotten password is reset with another emailed code.

**Kiosk phone** (Premium)

1. The owner opens „Team“ and creates an invite (QR code or 8 characters).
2. On the kiosk phone: install the app and open it from the home screen.
3. Choose „Ich arbeite hier mit“, scan or type the code, and name the phone, e.g.
   „Kiosk-Handy“.

The kiosk phone needs no email or password. An invite works once and expires after 7 days.
Creating a new invite cancels the previous one.

Because several people use the kiosk phone, bookings from it would all say „Kiosk-Handy“.
Proposed: at the start of a shift the phone asks „Wer arbeitet gerade?“ (a short name list
kept on that phone), and bookings show „Kiosk-Handy · Ali“. This is a name only, not a login;
see "Open decisions".

## Working together

- A change on one phone appears on the others, with the name of the person who made it.
- Without internet the app keeps working and sends the changes later.
- Two people selling the same product are both counted.
- A delivery can only be booked once. A shopping list entry can only be ticked off once.
- If two people edit the same note, product field or list entry, the later change wins.

## Leaving, and lost phones

- The owner can remove the kiosk phone. It can no longer see or change anything. Past
  bookings keep their names.
- If the kiosk phone is lost, replaced or the app is deleted, it cannot log back in, because
  there is no password. The owner removes the old entry and invites the new phone. The old
  entry occupies the seat until it is removed.
- The kiosk phone shows no purchase prices or figures, so leaving it in the shop is safe.
- The owner password is not for sharing. It allows everything, including deleting the shop,
  and it shows all purchase prices and figures.

## What changes in the code for the plans

Today's code knows Free (owner only, or owner + 1 on `main`) and Premium 20 € (owner + 3).
For Basis/Premium as above:

- `lib/planRules.ts`: replace Free by Basis, `BASIS_PRICE = '10 €'`, `PREMIUM_PRICE = '20 €'`,
  `BASIS_MEMBER_LIMIT = 0`, `PREMIUM_MEMBER_LIMIT = 1`; `planOf()` returns Basis or Premium.
- Database, new migration: `shops.plan` (`basis` | `premium`) next to `premium_until`, or a
  `paid_until` + `plan` pair; `private.member_limit()` returns 0 for Basis and 1 for Premium;
  `shop_snapshot` / `daily_json` return `daily` only with Premium (the server keeps collecting
  it for every shop, so an upgrade shows past weeks at once).
- `PRODUKT.md` and `HANDOVER.md`: prices and plan text.

## Moving Brudi Späti over

Brudi Späti runs on branch `brudi-kostenlos` at `brudispaeti.pages.dev`: no accounts, all
data on one phone. Steps once the account version (rebuilt in Lovable, wired to Supabase) is
ready:

1. In the old app: Einstellungen → Import & Export → „Komplette Sicherung (JSON)“, and
   keep the file. A new app on a different address cannot read the old phone's storage; the backup
   is the way over.
2. The owner installs the new app, registers, names the shop and imports the backup
   (`import_backup`).
3. The operator sets the shop to free Premium in Supabase: `premium_until = 2027-12-31`,
   `complimentary = true` (same terms as the `brudi-kostenlos` build).
4. Team → invite → set up the kiosk phone with the code.
5. Leave the old app installed for a week, until the owner and the kiosk phone both work
   with the new one.

## Open decisions

| Question                                                   | Proposed here                             |
| ---------------------------------------------------------- | ----------------------------------------- |
| May employees change the sales price of existing products? | Yes (not secret, often read off a tag)    |
| May employees delete products?                             | No                                        |
| May employees see sales bookings in the Verlauf?           | Yes; limit to own bookings if too much    |
| Auswertung only in Premium?                                | Yes                                       |
| Trial: 7 days Premium, then Basis or Premium must be paid? | Yes; without payment the app is read-only |
| „Wer arbeitet gerade?“ name picker on the kiosk phone?     | Yes, optional, name only, no login        |
| Annual price (e.g. 100 € / 200 € per year)?                | Later                                     |
| Book stock when ticking off a list entry, on by default?   | Yes                                       |
