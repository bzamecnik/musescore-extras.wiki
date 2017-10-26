The [MuseScore API documentation for plugin development](https://musescore.org/en/plugin-development/introduction) seem really outdated (~5 years old) and not in sync with the current MuseScore application (2.1.0). Let's try to document the current state here.

# global namespace

qmlplugin.cpp

* newElement(elementType: int)
  * `newElement(Element.MEASURE);`
  * `newElement(Element.TIMESIG);`
* Element
  * types: [ElementType](https://github.com/musescore/MuseScore/blob/ad066ac6e167f53384766c6d0e12483e27563921/libmscore/types.h#L25)
* curScore: Ms:Score - currently active score
* newScore(name: string, instrument: string, measures: int)
* writeScore(score: Ms::Score, path: string, extension: string): boolean
* readScore(path: string, noninteractive: boolean=false): Ms::Score

# Ms::Score

* addText(field: string, value: string): function
  * eg. `score.addText("title", "Foo Title");`
* appendMeasures(count): function
  * appends given number of empty measures at the end of score
* appendPart: function
* composer: string
* cropPage: function
* doLayout: function
* duration: number - duration in seconds
* endCmd: function
* endCmd: function
* excerpts: object (array)
* extractLyrics: function
* firstMeasure: object (Ms::Measure)
* firstMeasureMM: object (Ms::Measure)
* firstSegment: function (Ms::Segment)
* firstSegment: function (Ms::Segment)
* harmonyCount: number (int)
* hasHarmonies: boolean
* hasLyrics: boolean
* keysig: number (int)
* lastMeasure: object (Ms::Measure)
* lastMeasureMM: object (Ms::Measure)
* lastSegment: object (Ms::Segment)
* lyricCount: number (int)
* metaTag: function
* name: string
* newCursor: function (Ms::Cursor)
* nmeasures: number (int) - number of measures
* npages: number(int)
* nstaves: number (int) - number of staves (plural of staff) with voices
* ntracks: number (int)
* objectName: string
* objectNameChanged: function
* pageFormat: object (Ms::PageFormat)
* parts: object (array of Ms::Part)
* playlistChanged: function
* poet: string
* posChanged: function
* setMetaTag: function
* startCmd: function
* subtitle: string
* title: string - read-only
* updateRepeatList: function

# Ms::Measure

* _name: function
* bbox: object (QRectF)
* clone: function
* color: object (format: #000000)
* firstSegment: object (Ms::Segment)
* generated: boolean
* lastSegment: object (Ms::Segment)
* lineBreak: boolean
* nextMeasure: object (Ms::Measure)
* nextMeasureMM: object (Ms::Measure)
* objectName: string
* objectNameChanged: function
* pageBreak: boolean
* pagePos: object (QPointF)
* parent: object (Ms::System)
* placement: number
* pos: object (QPointF)
* prevMeasure: object (Ms::Measure)
* prevMeasureMM: object (Ms::Measure)
* selected: boolean
* spatium: number (float)
* subtypeName: function
* track: number (int)
* type: number (int)
* userName: function
* userOff: object (QPointF)
* visible: boolean

# Ms::Segment

* _name: function
* annotations: object (array)
* bbox: object (QRectF)
* clone: function
* color: object
* elementAt: function
* generated: boolean
* next: object (Ms::Segment)
* nextInMeasure: object (Ms::Segment)
* objectName: string
* objectNameChanged: function
* pagePos: object (QPointF)
* parent: object (Ms::Measure)
* placement: number (int)
* pos: object (QPointF)
* prev: object (Ms::Segment)
* prevInMeasure: object (Ms::Segment)
* segmentType: number (int)
* selected: boolean
* spatium: number (float)
* subtypeName: function
* tick: number (int)
* track: number (int)
* type: number (int)
* userName: function
* userOff: object (QPointF)
* visible: boolean

# Ms::Cursor

* add: function
* addNote: function
* element: object
* filter: number (int)
* keySignature: number (int)
* measure: object (Ms::Measure)
* next: function
* nextMeasure: function (Ms::Measure)
* objectName: string
* objectNameChanged: function
* rewind(type: int): function
  * type=0 - rewind to start of score
  * type=1 - rewind to start of selection
  * type=2 - rewind to end of selection
* score: object (Ms::Score)
* segment: object (Ms::Segment)
* setDuration: function
* staffIdx: number (int)
* tempo: number (float)
* tick: number (int)
* time: number 
* timeSignature: object (Ms::TimeSig)
* track: number (int)
* voice: number (int)

# Ms::TimeSig

Time signature.

* _name: function
* bbox: object (QRectF)
* clone: function
* color: object
* denominator: number (int)
* denominatorStretch: number
* denominatorString: string 
* generated: boolean
* groups: undefined
* numerator: number (int)
* numeratorStretch: number
* numeratorString: string
* objectName: string
* objectNameChanged: function
* pagePos: object (QPointF)
* parent: object
* placement: number
* pos: object (QPointF)
* selected: boolean
* setSig(numerator, denominator): function
* setSig: function
* showCourtesySig: boolean
* spatium: number (float)
* subtypeName: function
* track: number (int)
* type: number (int)
* userName: function
* userOff: object (QPointF
* visible: boolean

# Element

## Types

Defined in [scoreElement.cpp](https://github.com/musescore/MuseScore/blob/ad066ac6e167f53384766c6d0e12483e27563921/libmscore/scoreElement.cpp#L25)

type|index
----|-----
Element.INVALID|0
Element.SYMBOL|1
Element.TEXT|2
Element.INSTRUMENT_NAME|3
Element.SLUR_SEGMENT|4
Element.STAFF_LINES|5
Element.BAR_LINE|6
Element.STEM_SLASH|7
Element.LINE|8
Element.ARPEGGIO|9
Element.ACCIDENTAL|10
Element.STEM|11
Element.NOTE|12
Element.CLEF|13
Element.KEYSIG|14
Element.AMBITUS|15
Element.TIMESIG|16
Element.REST|17
Element.BREATH|18
Element.REPEAT_MEASURE|19
Element.TIE|21
Element.ARTICULATION|22
Element.CHORDLINE|23
Element.DYNAMIC|24
Element.BEAM|25
Element.HOOK|26
Element.LYRICS|27
Element.FIGURED_BASS|28
Element.MARKER|29
Element.JUMP|30
Element.FINGERING|31
Element.TUPLET|32
Element.TEMPO_TEXT|33
Element.STAFF_TEXT|34
Element.REHEARSAL_MARK|35
Element.INSTRUMENT_CHANGE|36
Element.HARMONY|37
Element.FRET_DIAGRAM|38
Element.BEND|39
Element.TREMOLOBAR|40
Element.VOLTA|41
Element.HAIRPIN_SEGMENT|42
Element.OTTAVA_SEGMENT|43
Element.TRILL_SEGMENT|44
Element.TEXTLINE_SEGMENT|45
Element.VOLTA_SEGMENT|46
Element.PEDAL_SEGMENT|47
Element.LYRICSLINE_SEGMENT|48
Element.GLISSANDO_SEGMENT|49
Element.LAYOUT_BREAK|50
Element.SPACER|51
Element.STAFF_STATE|52
Element.LEDGER_LINE|53
Element.NOTEHEAD|54
Element.NOTEDOT|55
Element.TREMOLO|56
Element.IMAGE|20
Element.MEASURE|57
Element.SELECTION|58
Element.LASSO|59
Element.SHADOW_NOTE|60
Element.TAB_DURATION_SYMBOL|61
Element.FSYMBOL|62
Element.PAGE|63
Element.HAIRPIN|64
Element.OTTAVA|65
Element.PEDAL|66
Element.TRILL|67
Element.TEXTLINE|68
Element.NOTELINE|69
Element.LYRICSLINE|70
Element.GLISSANDO|71
Element.BRACKET|72
Element.SEGMENT|73
Element.SYSTEM|74
Element.COMPOUND|75
Element.CHORD|76
Element.SLUR|77
Element.ELEMENT|78
Element.ELEMENT_LIST|79
Element.STAFF_LIST|80
Element.MEASURE_LIST|81
Element.HBOX|82
Element.VBOX|83
Element.TBOX|84
Element.FBOX|85
Element.ICON|86
Element.OSSIA|87
Element.BAGPIPE_EMBELLISHMENT|88
Element.MAXTYPE|89
