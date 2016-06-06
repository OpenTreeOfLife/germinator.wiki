### Use cases

Our initial use case is from the curation webapp, using the modal popup shown here:

[[/images/new-taxa-popup.png|width=500px]]

The request looks something like this:

```
{"taxa": [{"tag": tag, 
           "name": string, 
           "name_derivation": from controlled vocabulary (pulldown),
           "rank": rank (optional), 
           "parent": ottid,
           "source": curieorIRI,
           "source_type": from controlled vocabulary (pulldown),
           "comment": string},
          {"tag": tag, ...}],
 "study_id": the study id,
 "curator": some manner of identifying the curator}
```

The purpose of the tags is just to match the metadata in the request with the new OTT ids coming back in the response.

The response looks something like this:
```
{"id": additions id, "assignments": [{"tag": tag, "ott_id": ottid}, ...]}
```

The effect is to (a) create a new document that looks like the request with OTT ids added, and deposit it in a phylesystem-like github repository, (b) alert taxomachine that it needs to index the new taxa, (c) eventually tell smasher to add the new taxa to the next version of OTT.

The additions id gives the file location in the repository.  It is provided in case someone wants to edit it later. If we're lucky we won't need this in the webapp right away.