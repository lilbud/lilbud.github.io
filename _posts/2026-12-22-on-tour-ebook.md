---
title: "Bruce Springsteen On Tour eBook"
tags: project bruce ebook
excerpt: "Making a twenty-year-old book available online"
header:
  actions:
    - label: "Archive.org"
      url: "https://archive.org/details/bruce-springsteen-on-tour-dave-marsh"
---

```
Changelog:
- v0.01 (December 22, 2026): Initial Release of this eBook
```

From August to December of this year, I worked on creating an eBook of Dave Marsh's "Bruce Springsteen On Tour: 1968-2005". The book was originally published in 2006, and (to the best of my knowledge), hasn't been reprinted or re-released since that initial print run.

Dave is something of an important figure in the Bruce Springsteen universe, writing the first "official" biography of Bruce, _Born to Run: The Bruce Springsteen Story_. Dave wrote a follow-up in the 80s, _Glory Days: Bruce Springsteen in the 1980s_, and in 2003 a combined version of the previous two with new chapters (_Bruce Springsteen: Two Hearts: The Definitive Biography, 1972–2003_). All three of those books are available online in some form...except *On Tour*. One of Dave's last books published during his lifetime, and his last dedicated Bruce book. I bought my own copy a few years back and, following his passing in August, decided to fix that omission and somehow create a digital version to free this book from it's physical form.

Reason I say "somehow" is because I was initially unsure on *how* to go about this. *Bruce Springsteen On Tour: 1968-2005* is a 300-page, 12x12" coffee table book. This dwarfs every scanner I have access to. I attempted to build my own book scanner with a DSLR camera and a wooden cradle, but it didn't work out. The results were pretty poor, and with only one camera it would take forever to complete.

With that option ruled out (least for now), I settled on simply taking a phone picture of each page, and using OCR to extract the text. Getting the text was the goal, meaning the pictures didn't need to be all that good, just good enough so that the OCR tool could correctly read the text.

# OCR

With the page images in hand, I copied them onto my computer. Initially trying `ocrmypdf` (which I used for my *Backstreets Magazine* and *Point Blank Magazine* projects.) That tool uses an OCR process named "Tesseract" which works great...on high quality pictures of text. Anything less and the resulting text is an absolute mess, doubly so if your source is a magazine/newspaper with columnated text.

I instead settled on a different tool, using a local AI model named `glm-ocr`. I actually used this approach in the past when extracting info from Brucebases' ticket stub images, and that worked pretty well. The model was run using Ollama and a custom Python script written for this purpose. The script would go through the PDF page by page, sending it to the model, and saving the resulting text as markdown (which also preserved the bulk of the original formatting.) After some initial attempts and fine tuning the prompt/settings, I set it loose on the scans. Thirty minutes later, I had a pretty decent text version of the book.

Here is a comparison between Tesseracts result and that from GLM:

## Page 4

{% include figure popup=true img1="/assets/img/blog/2026-12-22-on-tour/004.jpg" alt="A scan of Page 4 of the original book before being run through OCR" caption="A scan of Page 4 of the original book before being run through OCR" %}

### Tesseract

```
40.5. 1141'S TRUE. Our task is basic: to slow down the Springsteen phenomenon for a little while and
see if catching it at a new angle will help find a way to hold on to a bigger piece of all that activity.
```
### GLM

```
ALL THAT’S TRUE. Our task is basic: to slow down the Springsteen phenomenon for a little while and see if catching it at a new angle will help find a way to hold on to a bigger piece of all that activity.
```

This is just a small example. The result is much better with GLM across the board. And this is one of the "better" page images. When the image is utter crap you get this:

## Page 22

{% include figure popup=true img1="/assets/img/blog/2026-12-22-on-tour/022.jpg" alt="A scan of Page 22 of the original book before being run through OCR" caption="A scan of Page 22 of the original book before being run through OCR" %}

### Tesseract

```
ON A DARK AND STORMY night in the spring of 1965, Tex Vinyard answered a knock on the door of his two-family house in Frechold, New Jersey. Tex, a blus-tering, slope-shouldered gan, opened the door toa
```
### GLM

```
ON A DARK AND STORMY night in the spring of 1965, Tex Vinyard answered a knock on the door of his two-family house in Freehold, New Jersey. Tex, a blustering, slope-shouldered man, opened the door to a
```

The Tesseract result eventually devolves into complete gibberish, not even resembling English or any other language. GLM, even on a poor image, runs circles around Tesseract. The final text was so good it required very little work on my end. Mostly removing image captions, the bottom "timeline" section, or featured quotes in the sidebar. The result isn't perfect, and some errors likely remain that I didn't catch, but it is at a point where I feel confident enough in the end result to release it.
# The eBook

With all the text in hand, and following a proofreading pass, I set about turning it into an eBook. Given that this was an actual book, I returned to the `StandardeBooks` toolset. My last attempt was trying to shove through a Wordpress blog, which failed. But an actual book should turn out better right? Well yes, but also not quite.

Their process is still kind of a pain, but this time I did manage to create an eBook. The resulting file was also pretty decent. However, due to the complicated process, I again opted for an alternate approach.

Merging all of the text into a single markdown file, I used Calibre's `ebook-convert` command line tool to create the eBook. The process there is **much** simpler and produces a similar quality result with about half the work of StandardeBooks. Again, I don't mean to down their toolset, just that is hasn't been right for my uses.

# The Result

The result is a ePub file which can be read on any device, including desktop, phone, and eReader.

With the exception of an opening blurb by me, which is a much shorter version of what I've written here, nothing was added by me that wasn't in the original book. I wanted to limit any edits to an absolute minimum, only really fixing any formatting issues from the OCR and fixing any notable errors. As mentioned, some errors likely remain, which will be fixed in later versions.

The book will be available on Archive.org, and an up to date link will be available at the top of this post. If any updated versions are released, the link will be updated and a note will be added as well.

Thanks for reading,  
Brian (December 22, 2026)