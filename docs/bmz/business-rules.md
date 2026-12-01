# Business rules

All business policies are validated, versioned and configurable per venue. No hardcoded resource names, prices or loyalty thresholds. Security and transactional integrity cannot be disabled.

## Configuration
Timezone, currency, opening hours, slot interval, supported durations, booking horizon, show-up grace, station capacity and tariffs, game/accessory compatibility and prices, loyalty programs, cancellation/refund rules, shift permissions and limit. Online minimum lead time: 10 minutes; inside cutoff only authorized staff offline/walk-in booking (not disconnected operation). Exactly 10 minutes assumed eligible. Validate on server clock. No bundles currently.

## Availability and pricing
Exclusive station reservations over half-open intervals [start,end); enforce full continuous duration, player capacity, active resources and shared accessory inventory transactionally. Partial availability informational only. Prices by station/player/duration; game replacement price takes precedence over accessory replacement then station; additive fees stack. Missing tariffs must reject or follow explicit configured fallback. No negative prices or decreasing charge with increasing billable duration under same tariff. Integer minor units and quote snapshots. Billing basis, multiple replacement price precedence and shift repricing pending.

## Booking and sessions
Stable booking UID; confirmed/live/completed/cancelled/no-show lifecycle; checkout holds separate. Record scheduled and actual times, actor and audit history. Show-up grace configurable; late arrivals manually resolved. No automatic shifting or shortening. Waiting does not reserve inventory or earn loyalty. Completion idempotent; prevent overruns conflicting with next booking. Cancellation releases resources and records reason; refund and late check-in rules pending.

## Manual shifts
Admin or customer if enabled; maximum one successful shift shared across actors. Failed attempts do not consume limit. Search any eligible later slot within configured horizon, not merely next slot; show partial/full availability, confirm only full original duration with same resources. Revalidate availability excluding original reservation and atomically update reservation plus immutable shift record with unique shift UID, booking UID, old/new intervals, actor, reason and timestamp. Original remains intact on failure. If no suitable slot, wait or cancel. No automatic selection.

## Loyalty
Configurable independent programs, thresholds, reward durations, periods, repeatability, eligibility/exclusions and expiry. Stable customer UID, immutable ledger, prevent double redemption; only eligible paid completed duration earns, not cancelled/no-show/free/waiting time. Historical records not retroactively changed by settings. Cross-price redemption, add-on coverage, actual versus billable earning and reservation timing pending.
