# Mijn 2027

Jaarplanner: https://ind-ing-bouwkunde-vr.github.io/Mijn-2027/

Een aparte app naast Voilà, met dezelfde login (zelfde Firebase-project). De gegevens staan in een eigen agenda (`calendars/planner-{uid}`, `app: 'planner'`) die Voilà niet toont. De planner leest deadlines en examens uit Voilà, maar past daar niets aan. Bij wijzigingen: `CACHE` in `sw.js` ophogen.
