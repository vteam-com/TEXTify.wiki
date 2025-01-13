Using this basic PNG image input

<img width="1709" alt="image" src="https://github.com/user-attachments/assets/b07d7fdb-70b2-4ab5-9709-a1f638a5dcfb" />

## The code to extract the text

```dart
// ignore_for_file: unnecessary_this

import 'dart:ui' as ui;

import 'package:flutter/material.dart';
import 'package:textify/textify.dart';

/// The entry point of the application. Runs the [MainApp] widget.
void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // load your image
  final ui.Image uiImage =
      await loadImageFromAssets('assets/samples/the-quick-brown-fox.png');

  // instentiate Textify once
  Textify textify = await Textify().init();

  // Optionally apply English dictionary word correction
  textify.applyDictionary = true;

  // extract text from the image
  final String extractedText = await textify.getTextFromImage(image: uiImage);

  runApp(
    MaterialApp(
      title: 'TEXTify example',
      home: Container(
        color: Colors.white,
        child: Text(
          extractedText, // <<< display the text here
          style: TextStyle(
            color: Colors.black,
            decoration: TextDecoration.none,
          ),
        ),
      ),
    ),
  );
}

```

## The resulting app running
<img width="1427" alt="image" src="https://github.com/user-attachments/assets/d007f797-2992-4793-bb23-c7dfe3bdf09d" />
