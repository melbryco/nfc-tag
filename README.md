# nfc-tag
NFC pet tag html app to copy the link into nfc pet tags. Live at https://tag.melbry.co

## Files

- `index.html`: the whole tag page. Opened without a link it shows the owner form; opened from a tag it shows the finder's page.
- `setup.html`: the setup guide at tag.melbry.co/setup. The QR code printed on the Taggies packaging opens it, so keep that address working.
- `CNAME`: the page's web address, for GitHub Pages.

## Changing the page

The colours, text and inputs are in the `tag-config` block in `index.html`. The layout and lettering are in the `<style>` block at the top. A change on `main` goes live by itself after a minute or two.

Two things would break tags already written, so never change them:

- **Slots.** Each input has a permanent `slot` number. Adding, removing or reordering inputs is safe, but never renumber a slot or give an old number to a new input. Slots 4, 7 and 8 belonged to the removed vet clinic inputs and stay reserved. Slot 9 is blood type. New inputs start from `nextSlot`.
- **The address.** Tags hold the page's full web address, so it has to stay at tag.melbry.co.
