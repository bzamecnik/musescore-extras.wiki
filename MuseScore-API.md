The [MuseScore API documentation for plugin development](https://musescore.org/en/plugin-development/introduction) seem really outdated (~5 years old) and not in sync with the current MuseScore application (2.1.0). Let's try to document the current state here.

# Ms::Score

* addText: function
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
* firstSegment: function
* firstSegment: function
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
* newCursor: function
* nmeasures: number (int) - number of measures
* npages: number(int)
* nstaves: number (int) - number of staves with voices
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