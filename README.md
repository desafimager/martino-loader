# Martino builder loader

A small offline page for the Martino Phrase Builder on a tablet. It holds no builder content itself:
you pick `martino-builder-offline.html` once and the page keeps it in the browser's storage and opens it
from then on, online or offline (a service worker caches this page).

Update the builder: open the page with `?update` at the end of the address and pick the new file.
