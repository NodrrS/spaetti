# Lovable brief: SpätiHelp with owner, employees and a shared shopping list

Stand: 08.12.2026. The rules behind this brief are in `ACCOUNT_CONCEPT.md`.

**How to use it**

1. Create a new Lovable project. Do **not** connect Supabase or Lovable Cloud yet; the
   backend gets wired later.
2. Paste the block under "Project knowledge" into the project's Knowledge settings.
3. Send prompts 1 to 8 one at a time. Check each in the preview before sending the next.

The app runs on a fake data layer that behaves like the real server: it filters by role
and rejects owner-only changes. When the backend is wired, only that layer is swapped.

---

## Project knowledge

```text
SpätiHelp — stock app for small kiosks (Späti) in Berlin. Mobile-first PWA, used one-handed
behind the counter. Live example shop: "Brudi Späti", owner Murat, kiosk phone used by Ali.

LANGUAGE
All UI text German, informal "du". Code, names and comments in English.
Formats: "1,50 €", "14:02", "Mo., 8.12.", German locale everywhere.

ROLES
Inhaber (owner, on the owner's personal phone) and Mitarbeiter = the kiosk's shared work
phone („Kiosk-Handy“), max. one per shop, only with Premium.
PLANS: Basis 10 €/Monat (owner alone, no kiosk phone, no Auswertung) and Premium 20 €/Monat
(owner + kiosk phone, shared live Einkaufsliste, Auswertung). Basis owners see Team and
Auswertung as a short Premium teaser with the price, not as working screens.
Both: see stock, sales prices, Pfand; book sales and stock changes; count; add and edit
products (except purchase price); Meldebestand/Sollbestand; Einkaufsliste (add, change, tick
off, remove); create orders, book deliveries; notes; activity feed; labels.
Owner only: purchase price (EK), margin, Warenwert, order totals in €, supplier offers and
price comparison ("Preise"), Auswertung (sales analytics), export/import/backup, delete
products, rename shop, plan, invite/remove employees, delete data or shop.
Employee only: leave the team.

OWNER-ONLY DATA RULE
For an employee the data layer returns products and order lines WITHOUT purchasePrice,
and no supplierPrices and no daily stats at all. The UI must treat a missing field as
"don't show this", never as 0. Owner-only screens and menu entries do not exist for
employees (no locked teaser, no disabled button); their routes redirect to the start screen.
This applies to toasts, empty states, share texts and totals too.

NO BACKEND YET
All data goes through the ShopApi interface in src/data/api.ts. Implement it as mockApi
(in-memory, persisted to localStorage). No Lovable Cloud, no Supabase, no auth provider.
The mock must behave like the future server: filter the snapshot by role, reject owner-only
ops for employees with error "owner_only", stamp names and times, emit an Activity for
every accepted op. Later it is replaced by a Supabase implementation (RPC shop_snapshot,
RPC apply_ops, Realtime on the activity table) without touching screens.

TYPES (src/data/types.ts)
type Role = 'owner' | 'member';
type Category = 'bier'|'softdrinks'|'spirituosen'|'snacks'|'suesses'|'tabak'|'haushalt';
  // labels: Bier, Softdrinks, Spirituosen, Snacks, Süßes, Tabak, Haushalt
type Unit = 'Flasche'|'Dose'|'Packung'|'Stück'|'Tüte';
type Product = { id: string; name: string; category: Category; unit: Unit; barcode?: string;
  stock: number; minStock: number /* Meldebestand */; parLevel: number /* Sollbestand */;
  packSize: number /* units per Kiste/Karton */; purchasePrice?: number /* owner only */;
  salesPrice: number; deposit: number; supplier: string; createdAt: string;
  updatedAt: string; updatedByName?: string };
type ShoppingItem = { id: string; productId?: string /* empty = free text */; name: string;
  quantity?: number; unitLabel?: string; note?: string; status: 'offen'|'erledigt';
  createdAt: string; createdByName: string; updatedAt: string; doneAt?: string;
  doneByName?: string };
type OrderLine = { productId: string; name: string; unit: Unit; packSize: number;
  quantity: number /* in units */; purchasePrice?: number /* owner only */ };
type Order = { id: string; supplier: string; status: 'offen'|'geliefert'; lines: OrderLine[];
  createdAt: string; createdByName?: string; receivedAt?: string; receivedByName?: string };
type Note = { id: string; title: string; body: string; createdAt: string; updatedAt: string;
  updatedByName?: string };
type MovementReason = 'verkauf'|'lieferung'|'zaehlung'|'schwund'|'korrektur'|'anlage'|'import';
type Movement = { id: string; productId: string; productName: string; delta: number;
  before: number; after: number; reason: MovementReason; note?: string; createdAt: string;
  actorName?: string };
type SupplierPrice = { id: string; productId: string; supplier: string; packPrice: number;
  packSize: number; note?: string; updatedAt: string };   // owner only
type DayStat = { sold?: number; delivered?: number; shrink?: number };  // owner only
type Member = { id: string; role: Role; displayName: string; joinedAt: string };
type Shop = { id: string; name: string; premiumUntil?: string; complimentary: boolean };
type Activity = { seq: number; memberId: string; actorName: string; kind: string;
  summary: Record<string, unknown>; feed: boolean; createdAt: string };
type ShopSnapshot = { seq: number; shop: Shop; me: Member; members: Member[];
  products: Product[]; movements: Movement[]; orders: Order[]; notes: Note[];
  shoppingItems: ShoppingItem[]; supplierPrices?: SupplierPrice[];
  daily?: Record<string /* YYYY-MM-DD */, Record<string /* productId */, DayStat>>;
  feed: Activity[] };

OPS (each op: { opId, kind, clientAt, ...fields })
product.create {product} · product.update {id, patch} · product.delete {id} [owner]
stock.adjust {productId, delta, reason} · stock.set {productId, value, reason}
count.finish {entries: {productId, counted, countedAt}[]}
shopping.add {item} · shopping.update {id, patch} · shopping.done {id, bookStock}
shopping.reopen {id} · shopping.delete {id} · shopping.clear_done {}
order.create {order} · order.receive {orderId} · order.delete {orderId}
note.create {note} · note.update {id, patch} · note.delete {id}
price.upsert {price} [owner] · price.delete {id} [owner] · shop.rename {name} [owner]
Server-side rules the mock copies: an employee's product.create/update loses purchasePrice
silently; order.create fills line purchasePrice from the product; shopping.done and
order.receive count only once; one open shopping item per product (second add → error
"already_on_list"); shopping.done with bookStock adds quantity as stock.adjust 'lieferung'.

API (src/data/api.ts)
interface ShopApi {
  snapshot(): Promise<ShopSnapshot>;
  apply(op: Op): Promise<{ status: 'ok' } | { status: 'rejected'; error: string }>;
  onActivity(listener: (activity: Activity) => void): () => void;
  createInvite(): Promise<{ code: string; expiresAt: string }>;
  removeMember(memberId: string): Promise<void>;
  leaveShop(): Promise<void>;
  renameMe(name: string): Promise<void>;
}
Screens update optimistically, then reconcile with the next snapshot.

DESIGN
Glass look: translucent cards with backdrop blur over soft glowing color blobs. Accent is a
pink→violet gradient. Dark theme by default, light theme available. Large touch targets
(min 48 px), big stock numbers, one main action per screen. Bottom tab bar:
Bestand · Zählen · Einkauf · Notizen · Mehr. Stock status colors: leer red, niedrig amber,
ok neutral. Toasts for teammates' changes: "Ali · Eiswürfel auf die Einkaufsliste".
```

---

## Prompt 1: app shell, roles and fake data

```text
Set up SpätiHelp as described in the project knowledge.

1. Create src/data/types.ts, src/data/api.ts (ShopApi) and src/data/mockApi.ts exactly as
   specified. Seed the demo shop "Brudi Späti" with owner Murat and the kiosk phone (Ali), plan Premium, and about
   25 realistic Späti products across all categories (beer, Mate, cola, energy drinks,
   snacks, sweets, tobacco, household), with stock, Meldebestand, Sollbestand, Gebinde,
   purchase and sales prices, Pfand and supplier (e.g. "Getränke Hoffmann", "Metro",
   "Edeka"). Make 5 products low or empty. Add a few movements, one open order and two
   shopping items.
2. A ShopProvider context with useShop(): snapshot, me, isOwner, apply(op), and a sync
   state (online / sending / offline) shown as a small dot in the header.
3. Bottom tab bar: Bestand, Zählen, Einkauf, Notizen, Mehr. Placeholder screens for now.
4. Sign-in flow (UI only, the mock accepts anything): start screen with two big buttons
   „Ich bin Inhaber“ and „Ich arbeite hier mit“. Owner: email + password, then 6-digit code
   from the email, then shop name. Employee: 8-character invite code shown as XXXX-XXXX
   (with a "QR-Code scannen" button), then first name.
5. A small floating "Dev" button (only in development) to switch between Inhaber Murat and
   Kiosk-Handy (Ali) without signing in again, a switch Basis/Premium, and a toggle "Kollege simulieren": while on,
   the other person adds a random shopping item or sells a product every 20 seconds, so
   live updates and toasts can be tested.
```

## Prompt 2: Bestand and products

```text
Build the Bestand tab and the product screens.

- List: search field (name, supplier, barcode), category chips, rows with name, supplier,
  big stock number with status color, and quick − / + buttons (stock.adjust with reason
  'verkauf' for −, 'korrektur' for +). Tiles at the top: Produkte, Nachordern (count at or
  below Meldebestand), and Warenwert (owner only).
- Product detail: stock, Meldebestand, Sollbestand, Gebinde, Verkaufspreis, Pfand,
  Lieferant, Barcode, "zuletzt geändert von Ali, 14:02", and the last bookings with who
  made them. Button "Auf die Einkaufsliste". Owner additionally sees Einkauf, Marge
  (€ and %), Warenwert and a section "Angebote" (supplier offers).
- Product form (new and edit): all fields; the EK field only for the owner. Delete button
  only for the owner. A product an employee created has no purchase price: the owner sees
  an "EK fehlt" badge on it in the list and in the detail.
- Check as Mitarbeiter Ali that no purchase price, margin or Warenwert shows anywhere.
```

## Prompt 3: Einkaufsliste (the main new feature)

```text
Build the Einkauf tab with a segmented control "Einkaufsliste | Bestellungen". This prompt
is the Einkaufsliste; Bestellungen comes next.

Purpose: the employee writes down at the shop what is missing; the owner sees it live while
shopping at Metro or the supermarket and ticks items off.

- List of open entries, newest first. Each row: round checkbox, name, quantity with unit
  ("2 Gebinde", "3 Säcke"), "noch 3 da" if given, note in small text, "Ali · 14:02".
  Free-text entries get a small "frei" tag.
- Tap the checkbox: entry becomes erledigt. For product entries show a toggle
  "Gleich in den Bestand buchen" (on by default) in a small confirm sheet; it sends
  shopping.done with bookStock. Undo for 5 seconds via toast.
- Erledigt section at the bottom, collapsed, with "Erledigte entfernen". Entries ticked
  more than 24 hours ago are hidden.
- "+" opens a bottom sheet: one search field over the products; if nothing matches, offer
  "„Eiswürfel“ als freien Eintrag hinzufügen". For products: quantity stepper with a
  Gebinde/Stück switch, optional "Noch da" number (also sends stock.set with reason
  'zaehlung'), optional note. For free text: quantity and a free unit field.
- Adding a product that is already open: no second entry. Show "Steht schon drauf
  (Ali, 14:02)" with a button to change the quantity.
- Button "Vorschläge übernehmen": adds every product at or below Meldebestand that is not
  on the list and not on an open order.
- Edit and delete via swipe or long-press. Editing on two phones: the later change wins.
- Badge with the number of open entries on the Einkauf tab.
- New entries appear immediately with a small clock icon until the api confirms them.
- Toast when the other person changes the list: "Ali · Eiswürfel auf die Einkaufsliste",
  "Murat hat Cola 0,5 abgehakt".
- No prices anywhere on this list, for anyone.
- Empty state: "Nichts zu besorgen" with a hint how to add something.

Test with "Kollege simulieren" switched on, once as Murat and once as Ali.
```

## Prompt 4: Bestellungen

```text
Build the Bestellungen section of the Einkauf tab: orders to suppliers that deliver.

- Suggestion: every product at or below Meldebestand, quantity up to Sollbestand, rounded
  up to whole Gebinde, minus what is already on open orders (open orders older than 14
  days don't count). Grouped by supplier, groups collapsed by default.
- Per line a stepper; a global Gebinde/Stück switch ("2 Gebinde (24 Flaschen)" vs
  "24 Flaschen").
  Remove a line from the suggestion for this session only. A search adds products that are
  not in the suggestion.
- Per supplier: "Kopieren" and "Teilen" with this text, then ask "Als bestellt markieren?"
  which sends order.create:
    Bestellung Getränke Hoffmann – Brudi Späti
    2 Gebinde (24 Flaschen) Berliner Kindl
- Orders list: offen / geliefert, who created and received them. "Geliefert" books every
  line into stock once (order.receive); a second tap does nothing.
- Order totals in € only for the owner.
```

## Prompt 5: Zählen

```text
Build the Zählen tab (stock count).

- Start: choose "Alle" or one category. Then go through the products one by one with a
  big number pad, or as a list with steppers; show the expected stock in small text.
- Remember the time each product was counted. Finish sends count.finish; show a summary
  "12 gezählt, 3 geändert" with the differences.
- A count in progress survives closing the app.
```

## Prompt 6: Notizen and Aktivität

```text
- Notizen tab: list with title and first line, editor with autosave, "zuletzt geändert
  von Ali". Delete with confirmation.
- Aktivität screen (bell icon in the header with a "neu" counter): what others did, newest
  first, e.g. "Ali · Cola 0,5 −1 (Verkauf)", "Ali hat Eiswürfel auf die Einkaufsliste
  gesetzt", "Murat hat die Lieferung von Metro gebucht". Opening it marks everything as seen.
  An employee never sees price changes or euro amounts here.
```

## Prompt 7: Mehr, Team and the owner-only screens

```text
Build the Mehr tab.

For everyone: own name (editable), role ("Inhaber" or "Mitarbeiter"), appearance (dark,
light, accent color), Etiketten (print shelf labels with sales price), Verlauf (all
bookings), Abmelden.

Owner only:
- Laden: shop name (editable), Paket ("Basis · 10 € im Monat", "Premium · 20 € im Monat" or
  "Premium (kostenlos) bis 31.12.2027").
- Team: list of people with role and join date; "Mitarbeiter einladen" shows an 8-character
  code as XXXX-XXXX plus a QR code, valid 7 days, one use; a new invite cancels the old one.
  "Entfernen" with confirmation. Shows "Kiosk-Handy: verbunden" or "noch nicht eingerichtet".
  With Basis: a teaser „Kiosk-Handy verbinden – mit Premium (20 € im Monat)“ instead.
- Preise: price comparison per product across supplier offers, cheapest unit price, saving
  per refill.
- Auswertung: sales per day (last 30 days), top sellers, "wird in den nächsten 7 Tagen
  leer", based on daily stats.
- Daten: export Excel / CSV / JSON backup, import CSV, restore a JSON backup, delete all
  data (type the shop name to confirm).

Employee only: "Team verlassen" with confirmation.

For an employee none of the owner-only entries exist, and opening their routes directly
redirects to Bestand.
```

## Prompt 8: role check

```text
Switch to Mitarbeiter Ali in the Dev menu and go through every screen, sheet, toast,
empty state and share text. No purchase price, margin, Warenwert, order total in €,
supplier offer, sales figure, export or team management may appear anywhere. Then try the
owner-only routes by URL; each must redirect. Fix what you find, and list what you checked.
```

---

## Later: wiring the real backend

Not for Lovable now; this is the checklist for when the backend is connected.

- Connect only the **test** Supabase project, never prod:
  URL `https://gjkfzyfplbqctgiivvts.supabase.co`, publishable key
  `sb_publishable_mDU7hgBwJB_bXcKtkpSHjg_gF94CKBc`. Turnstile site key in Lovable: the test
  key `1x00000000000000000000AA` (the test project accepts any token). Schema changes come
  as migrations from the repo (`npm run db:test`), not from Lovable's database editor.

- The Supabase project, the auth flows (email code for the owner, anonymous sign-in with
  Turnstile for employees) and the sync logic already exist in the Expo app: `lib/cloud/`
  (outbox, `syncCore.ts`, `sync.ts`, `session.ts`). Port them into a `supabaseApi` that
  implements the same `ShopApi`.
- `snapshot()` → RPC `shop_snapshot`; `apply()` → outbox + RPC `apply_ops`;
  `onActivity()` → Realtime on `activity`, plus `activity_private` for the owner.
- First build the server changes in `ACCOUNT_CONCEPT.md`: role filtering, `activity_private`,
  owner-only ops and the `shopping_items` table with its operations. Until then, the real
  server would still send purchase prices to employee phones.
