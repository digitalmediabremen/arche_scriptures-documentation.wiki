## Laser Engraving Ceramics

### Steps

The process of creating the laser engraved slabs of ceramics:

1. Make the clay slabs using flattening tool (forgot the name)
2. Put the clays to dry on a flat surface. To make sure that they don't naturally bend, leave a weighted flat object on top of the clay piece.
3. After they are flat enough not to bend any longer, bring them to the laser engraving.
4. The following laser engraving parameters work well for red-clay.
5. Bring the lasered clay piece to be fired. In order for the engraving to be uniform across the plate, the heat during the firing process needs to also be more-or-less uniform across the piece. 

### Results

![](https://github.com/digitalmediabremen/arche_scriptures-documentation/raw/main/images/placas_ceramica.png)

## Encoding the audio data

For the audio file to be encoded into a bit-image that is ready to be laser-engraved, there are multiple steps of conversion, compression and formatting that are necessary.

- convert .wav audio file to the minimal compression possible (8bit, 4000 sample rate)
- extract the raw waveform data out of the wavefile
- convert the 8bit numbers into 8 bits of `0` or `1`
- render the bit list into a grid of white and black squares.
- shape the bit grid to the dimensions of the clay piece which will be lasered

There are multiple ways in which this process can be greatly improved, certain approaches are intentionally avoided, such as more "abstract" modes of compression, which would make the data smaller but more fragile.

For cases in which the reading process needs to have a higher level of confidence, redundancy of data should be implemented, but that would require a much greater amount of space for the same amount of information.

![](https://github.com/digitalmediabremen/arche_scriptures-documentation/raw/main/images/Figure_8.png)

_translation of the audio voices into a 2d grid for later to be converted to bits_

## Plattengestaltung

To make the process of generating the sound image data more streamlined, I created this online tool which automatically converts the audio data to bits and exports it in .svg, which can be later directly used by the laser cutting software.

![](https://github.com/digitalmediabremen/arche_scriptures-documentation/raw/main/images/platten_gestaltung.png)

## Optical Character Recognition Attempts

In the initial phase of the research, I attempted to experiment with a system of Optical Character Recognition (OCR) in order to store bit data into the plate. With this approach it was expected to have a flexible method which would also be aesthetically fitting to aesthetics of archeology.

![](https://github.com/digitalmediabremen/arche_scriptures-documentation/raw/main/images/results.gif)