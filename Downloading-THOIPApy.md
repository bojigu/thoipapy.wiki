* open a terminal with an activated, empty python environment (see [[Installing python]])
* run `pip install "thoipapy>=2.1"`

Ask for version 2.1 or newer. Releases up to 1.2.0 (published 2018-2021) install without error but fail on the first prediction: the model they ship is a scikit-learn 0.23 pickle that no current scikit-learn can load.
