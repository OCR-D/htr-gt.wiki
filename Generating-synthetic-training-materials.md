Handwritten text recognition (as well as OCR) is nowadays always based on statistical models which resemble a probability distribution over assignments of binary-valued vectors to characters. These distributions are induced from (representative, ideally error-free) samples of possible image-text mappings, usually acquired from manual transcriptions of books, manuscripts or newspapers. Often, one is faced with the situation that for a particular script, language, period of time etc. not enough manually transcribed materials are available. That is when synthetically generated training materials can help: Instead of using images from real documents, artificial image are created using a computer font, some digital text and a font rendering engine.

[[images/ketos_suetterlin.png]]

# Generating line images using *ketos*

`ketos` is part of the OCR package [`kraken`](http://kraken.re). It falls back to [`Pango`](https://pango.gnome.org/) for the actual rendering and offers many ease-of-use options. The basic invocation needs a font argument and a text file:
```
$ ketos linegen -f "GL-Suetterlin" <(echo 'Das iſt der zweite Teſt.')
```
This results in:

[[images/ketos_suetterlin2.png]]

`ketos` applies a default degradation (i.e. a random introduction of noise) which can (and must be, as the example illustrates) be controlled via various parameters. To disable it, use:

```
$ ketos linegen --disable-degradation -f "GL-Suetterlin" <(echo 'Das iſt ein Teſt.')
```

The result will look like the clean image shown above.

# Generating line images with *text2image*

`text2image` is part of the training tools of the OCR package [Tesseract](https://github.com/tesseract-ocr/tesseract). It also uses `Pango` as the underlying font rendering engine. In contrast to `ketos`, `text2image` creates *page images* (instead of line images). A simple post processing step is needed to ensure the compatibility with the training procedures for `kraken`, `Calamari` and `Tesseract` (via `tesstrain`):

```
$ echo "Das iſt ein Teſt." > test.txt
$ text2image --text=test.txt --outputbase=test --font="GL-Suetterlin Medium"
$ convert test.tif -trim +repage text2image_suetterlin.png
```

Since `text2image` strictly operates on file input, the sample line has to be saved to an intermediate file. The result of the sample invocation looks like:

[[images/text2image_suetterlin.png]]

As with `ketos`, the generated line image is hardly readable. To disable the degradation, use:

```
$ echo "Das iſt der zweite Teſt." > test.txt
$  text2image --text=test.txt --outputbase=test --degrade_image=false --font="GL-Suetterlin Medium"
$ convert test.tif -trim +repage text2image_suetterlin2.png
```

`text2image` has two principle noising options: degradation and distortion. The former is activated per default while the later is not. The resulting image does not look as clean as the `ketos` version. It is not clear yet why this is the case.

[[images/text2image_suetterlin2.png]]

Degradation and distortion include multiple sub-processes, which can be activated separately.