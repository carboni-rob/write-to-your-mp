# Write to your MP

A single-page form that helps constituents write to their MP about the proposed £804 million Great British Railways ticketing website and app.

Live site: https://carboni-rob.github.io/write-to-your-mp/

- Finds the MP and their email address from a postcode, using the [UK Parliament Members API](https://members-api.parliament.uk/index.html).
- The sender picks one or two arguments and adds their own words.
- Opens the finished letter as a draft in the sender's own email. Nothing is sent automatically, and the site stores no personal details.

There is no build step: everything is in `index.html`. The arguments and subject lines are in the `POINTS` object.
