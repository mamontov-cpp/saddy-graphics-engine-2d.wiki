# Simple image format

## What is a simple image format?

A simple image format is a primitive lossless image format for storing an images. It's purpose is to have the fastest loading time for images.

## What are suitable images for storing in this format?

Due to one of goals of the engine (supporting old hardware), it's 32-bit POT-texture with equal height and width.

## Description

A file in simple image format must have an extension *.srgba and consist from following sections:

* 5 bytes signature, which must contain bytes "S", "R", "G", "B", "A"
* 1 byte which contains a logarithm of height and width of image by basement 2
* An array of 4 bytes (RGBA format), which describe an image from left to right, top to bottom.