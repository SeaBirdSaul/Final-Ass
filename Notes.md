## Explore Dataset

    Dataset consists of letter denoting notes hear in the .midi files. 
    These files consist of popular melodies from the top 5 singles from the years 1950 to 2022.
    These singles are passed through an extractor that copies the melodies into new file locations.
    The copies are then compared against their hear frequencies and their pitch representation is identified.
    The script isolates the octaves and reduces the pictehc to 12 pitch classes. (see table)
    Once the representative pitches are identified they are represented by a character. 
    These characters are places into a text file that represents the melody of the song.
    The character "R" is placed into the output to represent a period of rest between notes.
    The script places one "R" every 480 ticks without sound.
    The complete dataset is found in "inputMelodies.txt" and contains the full pitch characters and rest markers for each melody.
    Every melody is seperated by a new line in the file.
    Finally the text representations are augmented 5 times each.
    This augmentation shifts the pitch by one each time and ignores rest notes.
    These final changes are then saved in "inputMelodiesAugmented.txt", which is what our models will be trained off of.
    This means that for every original melody there are 5 similar melodies that follow the same pattern but do not share notes in the final dataset. 

    MIDI pitch class	Character	Meaning
    0	C	C
    1	c	C#
    2	D	D
    3	d	D#
    4	E	E
    5	F	F
    6	f	F#
    7	G	G
    8	g	G#
    9	A	A
    10	a	A#
    11	B	B

###### Suitability

    Based on the above explanation, the given dataset is suitable for training a machine learning model.
    If a model is trained off of the given dataset then the model will only learn pitch and rest patterns.
    Adittionally the dataset only contains the approximate rest notes, limiting each rest note to 480 ticks. 
    Similarly the dataset does not contain any information regarding octive, original timing (BMP), type of instrument being played and the tempo of the music.
    On top of this each note is taken without signifying its duration, meaning that there is no distinction between long or short notes. 
    