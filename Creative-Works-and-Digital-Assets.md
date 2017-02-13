# Introduction

The Research & Education Space follows the FRBR model for describing creative works and digital assets: there is a logical distinction between a conceptual creative work and one or more *expressions* of that work, some of which might be derived from one another. For example, an episode of a TV show is a creative work, but it can be expressed in a lot of different ways: a screenplay, a still image, an audio-only rendition, a clip of a filmed episode, an edit decision list (EDL), and so on.

Drawing a distinction between the two allows the platform to keep track of which resources are available to whom while maintaining proper links between them and the subjects they represent.

# Creative Works

```
</ex#id> a frbr:Work ;
  </ex#id> frbr:expression </ex.mp3> .
```

## Audio-visual works (TV, radio, film, YouTube clips, etc.)

```
</ex#id> a po:Clip ;
   foaf:isPrimaryTopicOf <https://www.youtube.com/watch?v=o9iQ8lIfyEs> .
   mrss:player <https://www.youtube.com/embed/o9iQ8lIfyEs> .
```

## Written works (books, articles, documents, etc.)

## Pictures (photographs, drawings, paintings, designs)

```
</ex#id> a schema:VisualArtwork .
```

# Digital Assets

Digital assets are instances of `foaf:Document` and/or `frbr:Expression`, although typically more specific subclasses should be employed to be useful.

```
</ex.html> a foaf:Document .
```

Note that the class that you use is dependent upon the *kind* of asset being conveyed, not the specific resource type necessarily. For example, an HTML web page might consist solely of a video player designed to be embedded into another page or application: in this instance, this is a *video asset* which is *delivered as an HTML-format document*.

## Text (web pages, PDFs, etc.)

```
</ex.pdf> a dcmitype:Text ;
    dct:title "Example document (PDF format)"@en ;
    dct:format <http://purl.org/NET/mediatypes/application/pdf> ;
    foaf:primaryTopic </ex#id> ;
    dct:licence <http://creativecommons.org/licenses/by/4.0/> .
``` 

## Text

## Video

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

```
</ex.mp3> a audio:Recording, dcmitype:Sound ;
   dct:format <http://purl.org/NET/mediatypes/application/zip> .
```

## Still images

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
* [`media:`](https://web-payments.org/vocabs/media)
* [`video:`](https://web-payments.org/vocabs/video)
* [`audio:`](https://web-payments.org/vocabs/audio)
* [`po:`](http://purl.org/ontology/po/)
* [`schema:`](http://schema.org/)
