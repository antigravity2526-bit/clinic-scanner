# clinic-scanner

Barcode scanner page for the dental clinic app ("scan with another device", internet mode).

The app opens this page through a QR code that carries the Supabase URL, the public (anon) key and a random channel name. The page reads barcodes with the phone camera and sends them to the app through Supabase Realtime. Nothing secret is stored here.

- `html5-qrcode.min.js`: [html5-qrcode](https://github.com/mebjas/html5-qrcode), Apache License 2.0.
