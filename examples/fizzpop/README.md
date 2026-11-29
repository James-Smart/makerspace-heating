# fizzPOP examples

Optional examples from running Makerspace Heating live at fizzPOP
(35 Coventry Street, Birmingham) on Home Assistant 2026.11.
Nothing in this folder is installed by the integration. Copy the bits
you want and change the entity ids if your names differ.

The calendar tags `electronics` and `digitalmanufacturing` are assumed.
They have not been seen in the heating calendar, so confirm each room's
Calendar tag under Settings → Devices & services → Makerspace Heating
before relying on them. An unknown tag does not heat the room, and it
shows up on `sensor.makerspace_heating_upcoming_heating` in `unknown_tags`.

## booking_dropdown.yaml

A script, and a second helper-based option, for adding a heating booking
to the Local Calendar. The recommended script opens a form with a room
dropdown, a start time, a length and a title. It writes the room `#tag`
into the event location, which is one of the fields the integration
searches. Two people can use that form at once. The helper option shares
one set of inputs, so two people filling it in at the same time overwrite
each other.

Checked live at fizzPOP on Home Assistant 2026.11: the calendar is a
Local Calendar that accepts create, update and delete, and
`calendar.create_event` exists. The notes in the file say which tags
were confirmed from real events. The writes themselves were still a
draft when this example was taken.

## script_heating_add_booking.json

The same Add heating booking script in the shape Home Assistant stores
for `script.heating_add_booking`: the script body, without the
top-level script key.

## dashboard_off_buttons.yaml

A Lovelace snippet for the heating dashboard. Each room's Boost tile
drops from full width to 9 of 12 columns, and an Off tile takes the
other 3. Off sets `select.<room>_boost_for` to `Off`, which is the
integration's own cancel-boost path (logged as a dashboard cancel).
The rest of the dashboard is left as it was on the live system.
