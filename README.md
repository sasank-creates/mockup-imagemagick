# ImageMagick Mockup Generator

A Python-based mockup generation tool using ImageMagick to create product mockups (bottles, t-shirts, mugs, clocks, frames, totebags, pillows) with custom images.

## Folder Structure

```
.
├── mockups/                 # Mockup generation scripts
│   ├── bottle_mockup.py     # Bottle product mockup generator
│   ├── tshirt_mockup.py     # T-shirt product mockup generator
│   ├── mug_mockup.py        # Mug product mockup generator
│   ├── clock_mockup.py      # Clock product mockup generator
│   ├── frame_mockup.py      # Frame product mockup generator
│   ├── totebag_mockup.py    # Totebag product mockup generator
│   ├── pillow_mockup.py     # Pillow product mockup generator
│   └── mockup_api.py        # API module for mockup generation
│
├── products/                # Product images and mockup inputs
│   ├── image1.png           # Sample product image 1
│   ├── image2.png           # Sample product image 2
│   ├── image.png            # Template product image
│   ├── bottle.png           # Bottle template
│   ├── tshirt.png           # T-shirt template
│   ├── mug.png              # Mug template
│   ├── clock.png            # Clock template
│   ├── frame.png            # Frame template
│   ├── totebag.png          # Totebag template
│   └── pillow.png           # Pillow template
│
├── tests/                   # Generated mockup results and test images
│   └── *-result*.png        # Generated mockup output files
│
├── requirements.txt         # Python package dependencies
├── README.md                # This file
└── .gitignore              # Git ignore rules
```

## Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/sasank-creates/imagemagick-draw.git
cd imagemagick-draw
```

### 2. Install Dependencies

First, ensure you have ImageMagick installed on your system:

**Ubuntu/Debian:**
```bash
sudo apt-get install imagemagick
```

**macOS:**
```bash
brew install imagemagick
```

**Windows:**
Download from [imagemagick.org](https://imagemagick.org/script/download.php)

### 3. Install Python Dependencies

```bash
pip install -r requirements.txt
```

Or create a virtual environment first:

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

### Running Individual Mockup Generators

Each mockup script can be run independently:

```bash
# Bottle mockup
python mockups/bottle_mockup.py -i products/image1.png -o tests/bottle-result.png

# T-shirt mockup
python mockups/tshirt_mockup.py -i products/image1.png -o tests/tshirt-result.png

# Mug mockup
python mockups/mug_mockup.py -i products/image1.png -o tests/mug-result.png

# Clock mockup
python mockups/clock_mockup.py -i products/image1.png -o tests/clock-result.png

# Frame mockup
python mockups/frame_mockup.py -i products/image1.png -o tests/frame-result.png

# Totebag mockup
python mockups/totebag_mockup.py -i products/image1.png -o tests/totebag-result.png

# Pillow mockup
python mockups/pillow_mockup.py -i products/image1.png -o tests/pillow-result.png
```

### Using the Mockup API

Use `mockup_api.py` for programmatic access:

```python
from mockups.mockup_api import generate_mockup

# Generate mockup
result = generate_mockup(
    product_type='bottle',
    input_image='products/image1.png',
    output_path='tests/result.png'
)
```

## Dependencies

- **Pillow** - Python Imaging Library for image processing
- **numpy** - Numerical computing
- **scipy** - Scientific computing
- **Wand** - Python bindings for ImageMagick

See `requirements.txt` for version details.

## File Descriptions

### Mockups Folder
- **bottle_mockup.py** - Creates mockups of custom images on bottle templates
- **tshirt_mockup.py** - Generates t-shirt mockups with custom prints
- **mug_mockup.py** - Creates mug product mockups
- **clock_mockup.py** - Generates clock face mockups
- **frame_mockup.py** - Creates framed image mockups
- **totebag_mockup.py** - Generates totebag mockups
- **pillow_mockup.py** - Creates pillow/cushion mockups
- **mockup_api.py** - Unified API for all mockup generators

### Products Folder
Contains template images and input images used for generating mockups

### Tests Folder
Output directory where generated mockup results are saved

## Output

Generated mockups are saved to the `tests/` folder with descriptive filenames:
- `bottle-result*.png` - Bottle mockups
- `tshirt-result*.png` - T-shirt mockups
- `mug-result*.png` - Mug mockups
- `clock-result*.png` - Clock mockups
- And so on...

## Contributing

Contributions are welcome! Feel free to submit issues and enhancement requests.

## License

[Add your license here]

## Support

For issues or questions, please open an issue on the GitHub repository.
