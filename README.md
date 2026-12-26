# Weather app for Flutter

A phone app that shows the weather where you are, with an hourly forecast and the next seven days. You can also search for a city.

The app is [FlutterWeather](https://github.com/ArizArmeidi/FlutterWeather) by ArizArmeidi, from 2021. This is my copy from December 2022.

**It doesn't run as it is.** It needs a Flutter version from before Dart 3 (3.7 or older), and the hourly and weekly forecasts use an OpenWeather address, One Call 2.5, that has been retired. The original has had updates since.

## If you want to try it

1. Get a key from [OpenWeather](https://openweathermap.org/api).
2. Put it in `apiKey` in `simple_weather/lib/provider/weatherProvider.dart`.
3. Change the One Call address in the same file to one your key can use.
4. Inside the `simple_weather` folder, run `flutter pub get` and then `flutter run`.

It wasn't run in December 2026.

Amir Soleimanian
