# Native API
Cash Register Printers were originally controlled by writing bytes via the serial port. It is meant to print in Portrait mode, with minimal formatting (bold, italics, underline, and a few different text sizes). Additionally it can generate & print barcodes, and it can store a few kilobytes of graphics, meant for printing the store's logo.

The Native API is [ESC/P](https://en.wikipedia.org/wiki/ESC/P). There's a [command reference](https://reference.epson-biz.com/modules/ref_escpos/index.php?content_id=82) available at Epson, but we found it much easier to work based on the samples included in the JavaPOS ADK.

# Bitmap API