# Basic Code

![image](https://user-images.githubusercontent.com/82621923/232076646-9e3e9582-a91f-477d-a6af-63de78cea184.png)

Página principal (main)
```dart
import 'package:flutter/material.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      debugShowCheckedModeBanner: false,
      home: HomePage());
}
```
Página secundária.
```dart
import 'package:flutter/material.dart';
class HomePage extends StatefulWidget {
  const HomePage({Key? key}) : super(key: key);

  @override
  State<HomePage> createState() => _HomePageState();
}
class _HomePageState extends State<HomePage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(),
    );
  }
}
```
________________________________________________________________________________________________________________________________________________________
________________________________________________________________________________________________________________________________________________________
________________________________________________________________________________________________________________________________________________________

# DateFormat

--- ADICIONAR NO pubspec.yaml -> adicinar e clicar em pubget.
```
dependences:
  flutter:
    sdk: flutter

  #the following...
  #use with the...
  curpentino_icons: ^1.0.2
  intl:
```

![image](https://user-images.githubusercontent.com/82621923/232080465-cc2ae442-1ed8-4369-aca1-b0a4c62ddbd3.png)
```dart
import 'package:intl/intl.dart';

print(DateFormat('dd/MMM/yyyy - hh:mm:ss').format(DateTime.now()));
```
![image](https://user-images.githubusercontent.com/82621923/232080509-3f090a60-157c-4bf0-96f5-81581dcfadfa.png)
```dart
import 'package:intl/intl.dart';

print(DateFormat('dd/MM/yyyy - hh:mm:ss').format(DateTime.now()));
```
________________________________________________________________________________________________________________________________________________________
________________________________________________________________________________________________________________________________________________________
________________________________________________________________________________________________________________________________________________________