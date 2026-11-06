
# Shakuhachi Notation: Kinko and Tozan

## 1. Introduction

**Kinko (琴古流)** and **Tozan (都山流)** are two major schools of shakuhachi music.

Both use traditional Japanese notation called *shakuhachi-fu* (尺八譜), but their systems differ in note symbols, rhythmic notation, fingerings, and performance instructions.

Unlike Western staff notation, shakuhachi notation is primarily a **fingering-based tablature**, although it also conveys pitch, rhythm, and playing techniques.

Traditionally, the notation is written vertically, read from top to bottom, with columns progressing from right to left.

## 2. Basic Notes: Kinko vs. Tozan

Both systems use Japanese katakana characters to represent notes.

For a standard 1.8 shakuhachi tuned to D, the five fundamental notes are:

| Western Pitch | Kinko Notation | Tozan Notation |
|---|---|---|
| D4 | ロ (Ro) | ロ (Ro) |
| F4 | ツ (Tsu) | ツ (Tsu) |
| G4 | レ (Re) | レ (Re) |
| A4 | チ (Chi) | チ (Chi) |
| C5 | リ (Ri) | ハ (Ha) |
| D5 | ロ (Ro, upper octave) | ロ (Ro, upper octave) |

**Main difference:** Kinko uses **Ri (リ)** for the fifth basic note, whereas Tozan uses **Ha (ハ)**.

These pitches assume a standard 1.8 shakuhachi. Longer or shorter instruments produce different absolute pitches while retaining the same basic fingerings.

## 3. Differences Between the Notation Systems

| Feature | Kinko-ryū | Tozan-ryū |
|---|---|---|
| Basic note syllables | Ro, Tsu, Re, Chi, Ri | Ro, Tsu, Re, Chi, Ha |
| Writing direction | Vertical | Vertical |
| Character shapes | Traditional, often brush-like | More standardized |
| Rhythmic notation | Dots, lines, and other marks | Different rhythmic symbols and subdivisions |
| Octave notation | Register-dependent marks | Register-dependent marks |
| Meri/Kari techniques | Specific symbols and note variants | Different symbols and fingering conventions |
| Musical tradition | Strong association with Kinko honkyoku | Strong association with Tozan repertoire and ensemble music |

Although both systems represent music for the same instrument, they are not completely interchangeable without translation.

## 4. Fingerings of the Basic Notes

A traditional shakuhachi has five finger holes:

- Four holes on the front of the instrument.
- One thumb hole on the back.
- Hole 1 is the lowest front hole.
- Hole 5 is the thumb hole.

### Fingering Symbols

- `●` = Closed hole
- `○` = Open hole

### Basic Fingering Chart

| Note | Hole 5 (Thumb) | Hole 4 | Hole 3 | Hole 2 | Hole 1 |
|---|---|---|---|---|---|
| Ro | ● | ● | ● | ● | ● |
| Tsu | ● | ● | ● | ● | ○ |
| Re | ● | ● | ● | ○ | ○ |
| Chi | ● | ● | ● | ○ | ○ |
| Ri / Ha | ● | ○ | ○ | ● | ● |

**Note:** These are representative basic fingerings. Alternative fingerings exist, especially for Ri/Ha, and fingering conventions can differ between schools.

## 5. Meri, Kari, and Additional Notes

Both notation systems provide special symbols for pitches outside the five basic notes.

### Meri (メリ)

*Meri* lowers the pitch by changing the blowing angle, frequently combined with partial covering of finger holes.

### Kari (カリ)

*Kari* raises the pitch by changing the blowing angle.

### Chu-meri (中メリ)

*Chu-meri* indicates an intermediate lowering of pitch.

### Dai-meri (大メリ)

*Dai-meri* indicates a deeper lowering of pitch.

### Otsu and Kan

Shakuhachi notation distinguishes different registers:

- **Otsu (乙):** Lower register.
- **Kan (甲):** Upper register.
- **Dai-kan (大甲):** Higher register used for extended notes.

The same fingering can produce notes in different registers depending on breath control and embouchure.

### Importance for Notation Conversion

Meri and Kari are especially important when converting between Kinko and Tozan notation.

The same sounding pitch may be represented by different fingering instructions depending on the school and musical context.

Consequently, converting notation requires more than simply replacing individual Japanese characters.

## 6. Rhythm and Musical Expression

Traditional shakuhachi notation incorporates rhythmic and expressive information.

Depending on the school and repertoire, notation can specify:

- Note duration and rhythmic subdivisions.
- Phrasing and breathing.
- Repeated notes.
- Finger ornamentation.
- Pitch bending.
- Vibrato and other expressive techniques.
- Changes between registers.

Kinko and Tozan use different conventions for some of these markings.

Traditional honkyoku compositions can also employ flexible rhythm that cannot always be represented precisely with Western note values.

## 7. Software Implementation

For a shakuhachi notation editor or score-conversion application, it is useful to separate the musical information from the notation used to display it.

### Recommended Data Model

Each musical note should contain independently defined properties:

| Property | Description |
|---|---|
| Pitch | Absolute or relative musical pitch |
| Register | Otsu, Kan, or Dai-kan |
| Fingering | Open and closed finger holes |
| Duration | Rhythmic value |
| Technique | Meri, Kari, Chu-meri, etc. |
| Ornamentation | Finger ornaments and articulation |
| Notation system | Kinko or Tozan |
| Symbol | School-specific displayed character |

### Advantages

This approach makes it possible to:

1. Display a composition in either Kinko or Tozan notation.
2. Convert between traditional notation and Western staff notation.
3. Preserve fingering and performance instructions.
4. Support different shakuhachi lengths and tunings.
5. Extend the notation model to additional schools.

**Important:** Accurate conversion of traditional repertoire may require retaining school-specific playing instructions that do not have exact equivalents in the other notation system.

## 8. References and Resources

### European Shakuhachi Society

Fingering charts, introductory materials, and resources for shakuhachi players.

https://shakuhachisociety.eu/resources/getting-started/

### MuseScore Shakuhachi Notation

Information about using shakuhachi fingering notation with MuseScore.

https://musescore.org/en/project/shakuhachi-notation-fingering-ms-1-46

---

*This document provides an introduction to Kinko and Tozan shakuhachi notation. Detailed symbols, alternative fingerings, rhythmic conventions, and ornamentation rules should be verified against authoritative notation references for each school.*
