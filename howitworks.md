# The "documentix" consists of:

## Files-layout:

###a Database (db/doc_db.db)  - sqlite with FTS4 for documents and searches
and a cacheing db (/tmp/doc_cache.db) - images are cached

###The main-worker module (doclib/pdfidx.pm)  which handles 
   - conversion of documents ( * -> pdf & pdf->ocr.pdf )
   - maintaining the database & meta info 
   - interfaces to external tools  (on the todo list to refactor)
   - interface with popfile for classification

###The web-server ( a top-level ) perl script client_server.pl  (multithreaded) ([[debug]])

###Some perl modules that provide service to the web-server:

   - feed.pm:   send (document/image/thumbnail) (or the cached version)
   - ld_r.pm:  do database queries and return json content of results
   - tags.pm:  Handle setting and getting tag's 

###The browser files:

index.html: main "html", describing the main page overview with templates for some bits&pieces

js/docidx.js:   queries the server for more pages or searches and handles the response json-data

js/upload.js:  manages uploads.
js/upload.css
js/docidx.css

External sources from some other projects:
web/viewer.html (pdf.js):  Mozilla pdf viewer
filedrop.js
jquery 
jquery.tagsinput.css
jquery.tagsinput.js
jquery.tagsinput.min.js
jsrender.js
wz_tooltip.js




## Concept

*All documents are managed using their hash (currently md5).
If you know the hash you can get the document.

*The url's   /docs/{type}/{hash}/{file-name}
Will return the requested document as {type}, "raw" returns whatever has been uploaded.
  raw|pdf|ico|thumb|lowres|pdfpage
 are valid.  (lowres and pdfpage are used for the pdf-edit feature which is currently outdated)

The file-name has no other meaning than what the user sees.

*Uploaded documents are captured in "incomming/{hash}/file-name"
The datbase also captures other pathes local-host or remote (future extension shared/distributed DB)

*Searches are cached! ( full text searching in a 11000 documents (2GB) library  for something like "that" takes 20 seconds for 6400 hits), from the cache it is around 1/2 sec.



