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
    This augmentation shifts the pitch by one each time.
    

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