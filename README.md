# Contact Lab

A desktop image preparation tool for resizing and converting image collections without changing the originals. It is useful when preparing website catalogs, documentation images, portfolio assets and batches of photographs for upload.

![Contact Lab with a resolution target loaded](docs/media/screenshot.png)

## Workflow

Open `run.bat` or run `sh run.sh` using Java 17 or later. Add or drop image files into the list, select an image and choose the maximum output dimensions, format and JPEG quality. Refresh the preview after changing settings. Export the batch into an existing destination directory. Files that collide with an existing output name are skipped, never replaced. The included resolution target is a synthetic image used to demonstrate image processing, not a stock photograph.

Build using `build.bat` or `sh build.sh` with a JDK.

## Resampling

The engine decodes each image using `ImageIO`, reading dimensions before pixel allocation and rejecting inputs exceeding 40 million pixels. A fit-inside transform calculates a scale that respects both requested dimension bounds. Upscaling is disabled by default.

```java
double scale = Math.min(s.width() / (double) src.getWidth(),
                        s.height() / (double) src.getHeight());
if (!s.upscale()) scale = Math.min(1, scale);
```

The aspect ratio is preserved subject to integer rounding. Larger reductions use repeated half-size bicubic passes followed by a final resampling pass. Intermediate images are flushed when no longer needed. PNG output preserves alpha, while JPEG uses an opaque white background and a configurable writer compression quality.

## Safe export

The destination filename includes the actual resulting dimensions. The engine writes a temporary image file inside the output directory, closes the writer and stream, and moves the completed file to its final name. The move is performed without a replace option. A pre-existing destination causes a skip; temporary files are cleaned up. The source files are never edited.

The interface captures export settings once per batch. Preview and export operations run in Swing workers so image decoding and encoding do not block the event-dispatch thread. A revision number prevents obsolete preview results from replacing the current selection.

## Complexity and practical limits

Resampling and decoding are proportional to the number of processed pixels, plus encoding work. Repeated halving creates a decreasing sequence of intermediate image sizes. The batch processes images sequentially rather than decoding the entire queue into memory. Preview rendering uses downscaled display copies. Output bounds are limited to 4,096 pixels in each dimension.

The application supports formats recognized by the installed Java ImageIO readers, including common PNG, JPEG, BMP and GIF files. GIF processing is limited to its first frame. Output is PNG or JPEG only. The encoder does not intentionally copy metadata or apply EXIF orientation. The preview shows the resized pixel image before JPEG compression; it does not predict the precise final file size or compression artifacts. Color-managed professional workflows and RAW files are outside the scope of this tool.

## Source layout

`Engine.java` handles safe image decoding, resizing, encoding and file placement. `Main.java` handles the queue, drag and drop, preview panes and background export. `examples/sample.png` is an original resolution target for reproducing the demonstration. `dist/app.jar` contains the executable.

## Verification

The resolution target (1,600 by 1,000 pixels) was exported as an 800 by 500 JPEG with the aspect ratio intact. Repeating the export into the same directory was rejected, leaving the existing output untouched. The desktop preview was executed under Linux. Windows execution and native Explorer drag-and-drop have not been verified.
