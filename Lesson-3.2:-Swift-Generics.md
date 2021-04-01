### Learning Objectives

### Guided Project Resources
* Starter
* Finished

# Lab Instructions

In this lab, you will build an app that allows users to play Morse code messages. The app will have a text field, where the user can enter a message, and a play button. There will be three modes of playback: haptic, visual, or both. “Haptic feedback” refers to the small taps and vibrations you feel when interacting with your device.

As you may know, Morse code represents letters and other symbols as combinations of short and long signals called dots and dashes. A Morse code message can be relayed in many forms, such as audible tones or flashing light. A Morse code pattern familiar to many is “SOS,” the international signal for distress, which is represented in Morse code by three dots, three dashes, and three dots: ● ● ● ■ ■ ■ ● ● ●.

Morse code follows several rules regarding the length of dots, dashes, and the spaces between them:
1. The length of a dot defines the unit of time; it is 1 unit long.
2. A dash is 3 units long.
3. The space between dots and dashes in the same character is 1 unit long.
4. The space between characters is 3 units long.
5. The space between words is 7 units long.

The following image shows the letters and digits in Morse code:

![Diagram of Morse Code alphabet](https://www.codebug.org.uk/assets/steps/540/image_1.png)

## Step 1
### Review Starter Project

* Starter project

Begin by reviewing the starter project for this lab. It includes a `MorseCodeSignal` enum defining `short` and `long` cases to represent dots and dashes. The `MorseCodeCharacter` struct has an array of `MorseCodeSignals` and defines a dictionary that maps letters, numbers, and some punctuation symbols to their Morse code equivalents. You can initialize an instance of `MorseCodeCharacter` using a `Character`, so long as it maps to a defined Morse code pattern. `MorseCodeSignal` and `MorseCodeCharacter` are the foundational models that make up words and, ultimately, messages.

Look over the two other models that are also provided. `MorseCodeWord` has a property that is an array of `MorseCodeCharacters`, and `MorseCodeMessage` has a property that is an array of `MorseCodeWords`. Finally, review the methods and outlets provided in `ViewController.swift` and the app's interface in `Main.storyboard`. Make sure you understand how everything works together.

## Step 2
### Set Up Playback Events

Your task for the lab is to add the following protocol and create two concrete types that adopt it, enabling a `MorseCodeMessage` to be played.

```swift
protocol MorseCodePlayer {
  func play(message: MorseCodeMessage) throws
}
```

Before you proceed, add the `MorseCodePlayer` protocol above as a new Swift file.

Take a moment to consider how a message will be played back over time, given the rules laid out above. There are two distinct events: on and off. Both events have an associated time duration (a dot is 1 unit of time, as is the space between signals within a letter, etc.). Swift offers a perfect solution to represent this: an `enum` with associated values.

* Create a new Swift file named “MorseCodePlaybackEvent” and define the following `enum`:

```swift
enum MorseCodePlaybackEvent {
  case on(TimeInterval)
  case off(TimeInterval)
}
```

* To allow for easy access of the associated `TimeInterval` value, add the following computed property to the `enum`:

```swift
var duration: TimeInterval {
  switch self {
    case .on(let duration):
      return duration
    case .off(let duration):
      return duration
  }
}
```

* You can now represent a sequence of these events using an array. For an SOS message, it would look like the following:

```swift
let sosEvents: [MorseCodePlaybackEvent] = [
  // S
  .on(1), .off(1), .on(1), .off(1), .on(1), .off(3),
  // O
  .on(3), .off(1), .on(3), .off(1), .on(3), .off(3),
  // S
  .on(1), .off(1), .on(1), .off(1), .on(1), .off(3)
]
```

* It would be helpful if `MorseCodeSignal`, `MorseCodeCharacter`, `MorseCodeWord`, and `MorseCodeMessage` each provided its own representation as an array of playback events—a perfect use case for a protocol! Add the following protocol in a new Swift file named “MorseCodePlaybackEventRepresentable.swift”:

```swift
protocol MorseCodePlaybackEventRepresentable {
  var playbackEvents: [MorseCodePlaybackEvent] { get }
}
```

* Rather than using literal `TimeInterval` values, like in the SOS example above, it would be best to define a unit of time for a Morse code signal. This will allow you to adjust it in one place if needed and help reduce errors. Add the following `TimeInterval` extension within `MorseCodePlaybackEventRepresentable.swift`:

```swift
extension TimeInterval {
  static let morseCodeUnit: TimeInterval = 0.2
}
```

* Make `MorseCodeSignal` adopt the `MorseCodePlaybackEventRepresentable` protocol by adding an extension (in `MorseCodePlaybackEventRepresentable.swift`). A signal will have a single playback event in its `playbackEvents` array. Recall that a short signal is 1 unit of time and a long signal is 3 units of time. Use a computed property to return an array containing a single “on” playback event for each case of `MorseCodeSignal` to satisfy the `playbackEvents` property from the protocol.

* With `MorseCodeSignal` adopting `MorseCodePlaybackEventRepresentable`, you'll next want to make `MorseCodeCharacter` adopt it. `MorseCodeCharacter` has a `signals` property, which is `[MorseCodeSignal]`. Now that `MorseCodeSignal` has a `playbackEvents` property, you can use the `signals` property to your advantage. The Morse code rules state that 1 unit of time is placed between each signal within the same character. You'll need to insert an `.off(morseCodeUnit)` between each signal to meet that requirement. Add an extension making `MorseCodeCharacter` adopt `MorseCodePlaybackEventRepresentable`. Come up with a solution for the `playbackEvents` computed property that uses the playback events from each `MorseCodeSignal` in the `signals` array and inserts an `off` event, of a single unit of time, between each signal.

* Now, you'll make `MorseCodeWord` adopt `MorseCodePlaybackEventRepresentable`. The solution should be very similar to what you used for `MorseCodeCharacter`, except that the `off` event between each character should be 3 units of time. Are you seeing a pattern?

* Finally, make `MorseCodeMessage` adopt `MorseCodePlaybackEventRepresentable`. At this point, you are likely seeing a pattern—one that might be reusable for each implementation.

## Step 3
### Create a Reusable Playback Event

Consider the following solution to the playbackEvents property for `MorseCodeCharacter`:

```swift
var playbackEvents: [MorseCodePlaybackEvent] {
  signals.flatMap { signal in
    signal.playbackEvents + [.off(.morseCodeUnit)]
  }
}
```

An `off(.morseCodeUnit)` event is appended to each signal's `playbackEvents`, and the `flatMap` function is used to return a flattened array containing the concatenated results.

An almost-identical solution can be used for `MorseCodeWord`:

```swift
var playbackEvents: [MorseCodePlaybackEvent] {
  characters.flatMap { character in
    character.playbackEvents + [.off(.morseCodeUnit * 3)]
  }
}
```

The only differences are that `characters` replaces `signals` and the duration for the `off` event is multiplied by 3. If these two values could be passed in, you could reuse the logic for each component of what ultimately makes up a `MorseCodeMessage`. Where could you make these values available? How about on the `MorseCodePlaybackEventRepresentable` protocol? Update the protocol to the following:

```swift
protocol MorseCodePlaybackEventRepresentable {
  var playbackEvents: [MorseCodePlaybackEvent] { get }
  var components: [MorseCodePlaybackEventRepresentable] { get }
  var componentSeparationDuration: TimeInterval { get }
}
```

To conform to this updated version of the protocol, each type needs to return a value for the `components` and `componentSeparationDuration` properties.

* Update each conforming type. `components` should return an array of the components that make up the type (e.g., for `MorseCodeWord`, this would be `characters`, while `MorseCodeSignal` would return an empty array as it has no components). Ensure you have no compilation errors before moving forward—this will tell you that each type conforms correctly.

* The next task is to write a protocol extension for `MorseCodePlaybackEventRepresentable` that provides a default implementation of `playbackEvents` using the protocol's new properties.

```swift
extension MorseCodePlaybackEventRepresentable {
  var playbackEvents: [MorseCodePlaybackEvent] {
    components.flatMap { component in
      component.playbackEvents + [.off(componentSeparationDuration)]
    }
  }
}
```

With the default implementation in place, you can remove the `playbackEvents` implementations on every type except `MorseCodeSignal`, resulting in very concise code. It should look close to the following:

```swift
extension MorseCodeSignal: MorseCodePlaybackEventRepresentable {
  var playbackEvents: [MorseCodePlaybackEvent] {
    switch self {
      case .short:
        return [.on(.morseCodeUnit)]
      case .long:
        return [.on(.morseCodeUnit * 3)]
    }
  }
 
  var components: [MorseCodePlaybackEventRepresentable] { [] }
  var componentSeparationDuration: TimeInterval { 0.0 }
}
 
extension MorseCodeCharacter: MorseCodePlaybackEventRepresentable {
  var components: [MorseCodePlaybackEventRepresentable] { signals }
  var componentSeparationDuration: TimeInterval { .morseCodeUnit }
}
 
extension MorseCodeWord: MorseCodePlaybackEventRepresentable {
  var components: [MorseCodePlaybackEventRepresentable] { characters }
  var componentSeparationDuration: TimeInterval { .morseCodeUnit * 3 }
}
 
extension MorseCodeMessage: MorseCodePlaybackEventRepresentable {
  var components: [MorseCodePlaybackEventRepresentable] { words }
  var componentSeparationDuration: TimeInterval { .morseCodeUnit * 7 }
}
```