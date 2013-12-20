While [Apache CouchDB](http://couchdb.apache.org) allows you to validate update of documents, it doesn't allows you to validate who can read a document. For that purpose we added to rcouch the possibility to validate docs on read.

Like `validate_doc_update`, the  function `validate_doc_read` validate if the document can be read by the current user.

ex:

    function(doc, userCtx) {
        if ((typeof doc.name !== 'undefined') && (doc.name != userCtx.name)) {
            throw({unauthorized: userCtx.name + ' cannnot read ' + doc._id});
        }
    }


will allow the current user to only read the documents where the properties name is the name of the user.

> **Note**: admins can always read the documents.