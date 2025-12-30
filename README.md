#codtechitsolutions-task 2

NAME:KIRUTHIKA K

INTERN ID:CTISO515

**Introduction**

Text-to-Speech (TTS) technology allows computers to convert written text into spoken audio. This program uses Python and the pyttsx3 library to transform a text message into audible speech. 
Unlike online TTS solutions, pyttsx3 works offline, making it fast and reliable.
This project demonstrates how Python can generate speech from text and provides a basic example for learning and experimentation.

**Project Overview**

The purpose of this project is to create a simple Python program that:
Converts a fixed text message into spoken audio.
Plays the generated audio through the computer’s speakers.
Can be extended to read longer messages or multiple sentences.
In this example, the program speaks a personal introduction and hobbies, making it a good foundation for interactive TTS applications.

**Methodology**

The methodology followed in this project includes:
1.Selecting a Text-to-Speech Library
pyttsx3 is chosen because it works offline and supports multiple voices and speech rates.

2.Writing the Text Message
Create a variable containing the text to be spoken.

3.Initializing the TTS Engine
Use pyttsx3.init() to set up the engine.

4.Generating Audio Output
Use engine.say(text) to queue the text for speech.
Use engine.runAndWait() to play the audio.

5.Optional Enhancements
Add pauses between sentences using time.sleep() if desired.
Save the audio to a file for reuse.

**Implementation**

The implementation steps in the program are:
1.Import Libraries
import pyttsx3
import time

2.Initialize TTS Engine
engine = pyttsx3.init()

3.Write the Text Message
text = (
    "Hi, I am Kiruthika. How are you? "
    "I hope you are having a great day. "
    "I like to play badminton in my free time. "
    "Learning Python is fun and interesting. "
    "Hello again, this is Kiruthika speaking."
)

4.Speak the Text
engine.say(text)
engine.runAndWait()

5.Print Confirmation
print("Audio played successfully!")

**Techniques & Tools Used**

Text-to-Speech (TTS)-Converts written text into audible speech

Python 3.x-Programming language used for implementation

pyttsx3 Library-Python library for offline TTS, supports multiple voices and speech rates

time Library-Allows adding delays or pauses between sentences (optional)

Offline Processing-Ensures TTS works without internet connection

**Applications**

Voice Assistants – Such as Alexa, Siri, Google Assistant.

Educational Tools – Reading lessons aloud for students.

Accessibility – Helps visually impaired users by reading text aloud.

Interactive Applications – Games, quizzes, or automated announcements.

Personal Projects – Generating speech for greetings or messages.

**Step-by-Step Code Explanation**

import pyttsx3
import time

Step 1: Import the necessary Python libraries.
pyttsx3 for text-to-speech.
time for optional delays between sentences.
engine = pyttsx3.init()

Step 2: Initialize the TTS engine. This sets up the speech engine for speaking text aloud.
text = (
    "Hi, I am Kiruthika. How are you? "
    "I hope you are having a great day. "
    "I like to play badminton in my free time. "
    "Learning Python is fun and interesting. "
    "Hello again, this is Kiruthika speaking."
)

Step 3: Write the text message to be spoken.
You can make it longer or add more sentences for longer audio.
engine.say(text)
engine.runAndWait()

Step 4:
engine.say(text) queues the text for speech.
engine.runAndWait() plays the queued audio through your computer speakers.
print("Audio played successfully!")

Step 5: Confirmation message printed in the console to indicate the audio has been played.

**Conclusion**

This project demonstrates a simple yet effective Text-to-Speech system using Python.
It converts a fixed text message into spoken audio, allowing computers to interact audibly with users.



