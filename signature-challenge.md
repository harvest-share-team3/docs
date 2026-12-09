# signature challenge: which shelter gets the offer

## problem

when a donor posts food, matching service has to pick who gets told. easiest thing is to tell every shelter that could take it. problem is every shelter gets spammed for every offer, and whoever clicks first wins even if the food doesnt really fit there. a tiny pantry getting a message about 40 trays is just noise.

## what i did

split it into two steps. first who is allowed, then who gets picked.

who is allowed is one sql query in ShelterRepository. shelter has to be open right now, have capacity >= quantity, be able to store that type of food (ambient, chilled, frozen), and not have that category on its excluded list. expired offers get dropped before this even runs.

who gets picked is a MatchingStrategy. two of them:

- broadcast: everyone eligible gets notified. this is the baseline.
- best fit: only the shelter with the least spare room. tie goes to whoever is open longest. small offers go to small shelters, big ones stay free for big offers.

its one property, matching.strategy, so you can switch without touching code. the strategy is just a plain function with no spring in it so its easy to test.

matches get written in the same transaction as the processed_event row, and the OfferMatched and NotificationRequested events only go out after commit. if rabbit redelivers the same OfferPosted it gets ignored, so a shelter never gets the same donation twice.

## results

ran 20 random offers (quantity 1 to 50, fixed seed) against 4 shelters with capacity 10, 15, 15, 50:

| strategy | offers matched | shelters notified |
| --- | --- | --- |
| broadcast | 20 | 29 |
| best fit | 20 | 20 |

same offers get matched, about 30% fewer notifications. the test checks both, best fit never loses an offer that broadcast would match and it always notifies fewer.

eligibility rules are each tested against real postgres (too small, closed, wrong storage, excluded, nothing fits). end to end is tested with the stream test binder: one offer in, one match row and both events out, duplicate ignored, expired not matched.

## limits

- best fit only tells one shelter. if they never respond the offer just sits. fix would be a timeout that reruns matching without them.
- capacity is per offer, not a running total. a shelter that just took 40 trays still looks empty. would need to track accepted quantity per day.
- hours are compared in utc since thats what the containers run in.
- shelters are seeded by migration, there is no receiver service yet.
- 20 offers shows the direction, not the real size of the difference.
