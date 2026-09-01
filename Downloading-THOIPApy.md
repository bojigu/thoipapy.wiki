Open a terminal with an activated, empty python environment (see [[Installing python]]), then:

```bash
pip install "thoipapy>=3.0"
```

Ask for version 3.0 or newer. Releases up to 1.2.0 install without error but fail on the first prediction: the model they ship is a scikit-learn 0.23 pickle that no current scikit-learn can load. 2.0.0 and 2.1.0 run, but they pass the protein name to a shell, and they score the wrong sequence with rate4site whenever the protein name contains a hyphen.
