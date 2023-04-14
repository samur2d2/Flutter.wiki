
![image](https://user-images.githubusercontent.com/82621923/232083342-b7d42534-2b1b-4516-90c0-6fc69ce7a8e0.png)
![image](https://user-images.githubusercontent.com/82621923/232083622-f3004ca9-3d40-4ded-a8a0-2c6eccd8980d.png)

```dart
import 'package:flutter/material.dart';

class WidgetTest extends StatefulWidget {
  const WidgetTest({Key? key}) : super(key: key);

  @override
  State<WidgetTest> createState() => _WidgetTestState();
}

class _WidgetTestState extends State<WidgetTest> {
  final TextEditingController myController = TextEditingController();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Expanded(
          child: TextField(
            controller: myController,
            decoration: const InputDecoration(
              border: OutlineInputBorder(),
              labelText: 'Escreva seu email',
              hintText: 'Ex. exemple@email.com'
            ),
          ),
        ),
      ),
    );
  }
}

```