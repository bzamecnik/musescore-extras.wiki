The [MuseScore API documentation for plugin development](https://musescore.org/en/plugin-development/introduction) seem really outdated (~5 years old) and not in sync with the current MuseScore application (2.1.0). Let's try to document the current state here.

# global namespace

* newElement(element: Element)
  * `newElement(Element.MEASURE);`
  * `newElement(Element.TIMESIG);`
* Element
  * types: [ElementType](https://github.com/musescore/MuseScore/blob/ad066ac6e167f53384766c6d0e12483e27563921/libmscore/types.h#L25)
* newScore(name: string, instrument: string, measures: int)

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

* # Ms::TimeSig

* Time signature.

* Debug: _name: function
* Debug: bbox: object (QRectF)
* Debug: clone: function
* Debug: color: object
* Debug: denominator: number (int)
* Debug: denominatorStretch: number
* Debug: denominatorString: string 
* Debug: generated: boolean
* Debug: groups: undefined
* Debug: numerator: number (int)
* Debug: numeratorStretch: number
* Debug: numeratorString: string
* Debug: objectName: string
* Debug: objectNameChanged: function
* Debug: pagePos: object (QPointF)
* Debug: parent: object
* Debug: placement: number
* Debug: pos: object (QPointF)
* Debug: selected: boolean
* Debug: setSig(numerator, denominator): function
* Debug: setSig: function
* Debug: showCourtesySig: boolean
* Debug: spatium: number (float)
* Debug: subtypeName: function
* Debug: track: number (int)
* Debug: type: number (int)
* Debug: userName: function
* Debug: userOff: object (QPointF
* Debug: visible: boolean
