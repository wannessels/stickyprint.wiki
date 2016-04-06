# Native API
Cash Register Printers were originally controlled by writing bytes via the serial port. It is meant to print in Portrait mode, with minimal formatting (bold, italics, underline, and a few different text sizes). Additionally it can generate & print barcodes, and it can store a few kilobytes of graphics, meant for printing the store's logo.

The Native API is [ESC/P](https://en.wikipedia.org/wiki/ESC/P). There's a [command reference](https://reference.epson-biz.com/modules/ref_escpos/index.php?content_id=82) available at Epson, but we found it much easier to work based on the samples included in the JavaPOS ADK.

# Bitmap API
To actually print large, readable text we generate bitmaps and rotate (from landscape to portrait mode). The one limitation you have to watch out for is the very limited buffer for receiving graphics. However because the printer can only print in black, you can use 1-bit bitmaps to create very small files. We've successfully printed a 58mm x 750mm note.

We have 2 ways of generating images from text: the first uses Java Imaging API to generate an image from 2 lines of text, the second uses [CSSBox](https://github.com/radkovo/CSSBox) to generate an image from html.

See [ImageRenderServiceImpl](https://github.com/wannessels/stickyprint/blob/master/stickyprint-core/src/main/java/be/cegeka/stickyprint/core/ImageRenderServiceImpl.java) and [PrintingApplicationServiceImpl](https://github.com/wannessels/stickyprint/blob/master/stickyprint-core/src/main/java/be/cegeka/stickyprint/core/PrintingApplicationServiceImpl.java) for implementation details.

