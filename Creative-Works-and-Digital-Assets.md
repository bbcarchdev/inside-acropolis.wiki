# Contents

1. [Introduction](#introduction)
2. [Creative works](#creative-works)
    1. [Audio-visual works](#audio-visual-works-tv-radio-film-youtube-clips-etc)
    2. [Written works](#written-works-books-articles-documents-etc)
    3. [Pictures](#pictures-photographs-drawings-paintings-designs)
3. [Digital assets](#digital-assets)
    1. [Text](#text-web-pages-pdfs-etc)
    2. [Video](#video)
    3. [Audio](#audio)
    4. [Still images](#still-images)
    5. [Interactive media](#interactive-media)
    6. [Software](#software)
4. [Vocabularies](#vocabularies)

# Introduction

The Research & Education Space follows the FRBR model for describing creative works and digital assets: there is a logical distinction between a conceptual creative work and one or more *expressions* of that work, some of which might be derived from one another. For example, an episode of a TV show is a creative work, but it can be expressed in a lot of different ways: a screenplay, a still image, an audio-only rendition, a clip of a filmed episode, an edit decision list (EDL), and so on.

Drawing a distinction between the two allows the platform to keep track of which resources are available to whom while maintaining proper links between them and the subjects they represent.

Many vocabularies blur this distinction, however, so it may be helpful to think of *expressions* being a specialisation of *works*.

# Creative Works

* Primary class: `frbr:Work`
* Equivalent classes: `schema:CreativeWork`, `dbpedia:Work`, `bibo:Document`

```
</ex#id> a frbr:Work ;
  </ex#id> frbr:expression </ex.mp3> .
```

### Properties

* `mrss:content`, `media:download`, `frbr:expression`, `<http://etree.linkedmusic.org/vocab/audio>`: Specifies the URL of a directly-accessible media resource, which should be the subject of a set of triples describing it.
* `schema:thumbnailUrl`, `foaf:depiction`, `foaf:thumbnail`, `media:depiction`, `po:depiction`, `media:thumbnail`, `tate:thumbnailUrl`, `wikidata:P18`: specifies the URL of an image resource (typically in JPEG format) which represents the work.
* `mrss:player`: The URL of an embeddable playback page to view or listen to the work

## Audio-visual works (TV, radio, film, YouTube clips, etc.)

* Classes: `po:Clip`, `po:Episode`, `po:Version`, `po:OriginalVersion`, `po:Programme`, `po:Brand`, `po:Series`, `po:ProgrammeItem`, `schema:Episode`, `schema:TVSeries`, `schema:TVEpisode`, `schema:MusicComposition`, `schema:Movie` 

```
</ex#id> a schema:MusicComposition ;
   dct:title "John Wayne"@en ;
   foaf:isPrimaryTopicOf <https://www.youtube.com/watch?v=o9iQ8lIfyEs> ;
   mrss:player <https://www.youtube.com/embed/o9iQ8lIfyEs> .
```

## Written works (books, articles, documents, etc.)

* Classes: `bibo:Article`, `bibo:AcademicArticle`, `bibo:Book`, `bibo:BookSection`, `bibo:Brief`, `bibo:Chapter`, `bibo:Email`, `bibo:Excerpt`, `bibo:Issue`, `bibo:Journal`

## Pictures (photographs, drawings, paintings, designs)

* Classes: `schema:VisualArtwork`, `bibo:Image`, `tate:Artwork`, `schema:Painting`, `schema:Photograph`

```
</ex#id> a schema:VisualArtwork .
```

# Digital Assets

* Primary class: `foaf:Document`
* Equivalent classes: `frbr:Expression`, `schema:DigitalDocument`

Digital assets are instances of `foaf:Document` and/or `frbr:Expression`, although typically more specific subclasses should be employed to be useful.

```
</ex.html> a foaf:Document .
```

Note that the class that you use is dependent upon the *kind* of asset being conveyed, not the specific resource type necessarily. For example, an HTML web page might consist solely of a video player designed to be embedded into another page or application: in this instance, this is a *video asset* which is *delivered as an HTML-format document*.

## Text (web pages, PDFs, etc.)

* Classes: `dcmitype:Text`, `schema:Article`, `schema:Book`, `schema:WebPage`
```
</ex.pdf> a dcmitype:Text ;
    dct:title "Example document (PDF format)"@en ;
    dct:format <http://purl.org/NET/mediatypes/application/pdf> ;
    foaf:primaryTopic </ex#id> ;
    dct:licence <http://creativecommons.org/licenses/by/4.0/> .
``` 

## Video

* Classes: `dcmitype:MovingImage`, `schema:VideoObject`, `video:Recording`

```
</ex.mp4> a video:Recording, dmcitype:MovingImage .
```

It is important to describe the objects of `mrss:player` and `mrss:content` triples if you employ them as part of the description of a creative work. For example:

```
<https://www.youtube.com/embed/o9iQ8lIfyEs> a video:Recording, dcmitype:MovingImage ;
   dct:title "Lagy Gaga - John Wayne - VEVO"@en ;
   <http://purl.org/NET/mediatypes/text/html> .
```

With these triples about the YouTube embed URL, the platform is able to properly recognise it as a generally-accessible embedded video player and return it in queries for topics with associated media.

## Audio

* Classes: `dcmitype:Sound`, `audio:Recording`

```
</ex.mp3> a audio:Recording, dcmitype:Sound ;
   dct:format <http://purl.org/NET/mediatypes/application/zip> .
```

## Still images

* Classes: `dcmitype:Image`, `foaf:Image`, `dmcitype:StillImage`

```
</ex.jpeg> a foaf:Image, dcmitype:Image ;
    dct:format <http://purl.org/NET/mediatypes/image/jpeg> ;
    exif:width 1920 ;
    exif:height 1080 .
```

## Interactive media

```
</ex.html> a dcmitype:InteractiveResource ;
  dct:format <http://purl.org/NET/mediatypes/text/html> .
```

## Software

```
</ex:zip> a dcmitype:Software ;
  dct:format <http://purl.org/NET/mediatypes/application/zip> .
```

# Vocabularies

* [`dct:`](http://purl.org/dc/terms/)
* [`dcmitype:`](http://purl.org/dc/dcmitype/)
* [`frbr:`](http://vocab.org/frbr/core#)
* [`foaf:`](http://xmlns.com/foaf/0.1/)
* [`mrss:`](http://www.rssboard.org/media-rss)
* [`media:`](http://purl.org/media#)
* [`video:`](http://purl.org/media/video#)
* [`audio:`](http://purl.org/media/audio#)
* [`po:`](http://purl.org/ontology/po/)
* [`bibo`:](http://purl.org/ontology/po/)
* [`schema:`](http://schema.org/)
* [`dbpedia:`](http://dbpedia.org/ontology/)
* [`tate:`](http://www.tate.org/ontologies/collection#)