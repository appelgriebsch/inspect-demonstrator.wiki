# Data Structures

## Semantic Web

### Book

```javascript
{
  @context: 'http://schema.org',
  @type: 'Book',
  about: 'string',                      // subject
  alternativeHeadline: 'string',
  author: Organization | Person,
  bookEdition: 'string',
  bookFormat: EBook | Hardcover | Paperback,
  datePublished: Date,
  description: 'string',
  fileFormat: 'string',                 // mime type
  headline: 'string',                   // title
  isbn: 'string',
  keywords: 'string',                   // separated by comma
  name: 'string',
  numberOfPages: int,
  publisher: Organization | Person,
  thumbnailUrl: ImageObject,
  url: URL                              // origin of book
}
```

### Article

```javascript
{
  @context: 'http://schema.org',
  @type: 'Article',
  about: 'string',                      // subject
  alternativeHeadline: 'string',  
  author: Organization | Person,
  datePublished: Date,
  description: 'string',
  fileFormat: 'string',                 // mime type
  headline: 'string',                   // title
  keywords: 'string',                   // separated by comma
  name: 'string',
  publisher: Organization | Person,
  thumbnailUrl: ImageObject,
  url: URL                              // origin of book
}
```

### Web Site

```javascript
{
  @context: 'http://schema.org',
  @type: 'WebSite',
  about: 'string',                      // subject
  alternativeHeadline: 'string',
  author: Organization | Person,
  datePublished: Date,
  description: 'string',
  fileFormat: 'string',                 // mime type
  headline: 'string',                   // title
  keywords: 'string',                   // separated by comma
  name: 'string',
  thumbnailUrl: ImageObject,
  url: URL                              // origin of book
}
```

### Activity

```javascript
{
  @context: 'http://schema.org',
  @type: 'string',
  actionStatus: 'string',
  agent: {
    name: 'string'                                  // name of user
  },
  description: 'string',                            // a printable description of the activity
  endTime: DateTime,                                // end date time
  error: {                                                  // error if it has happened
    description: '${errorDescription}',
    name: '${errorName}'
  },
  image: '${icon}',                                         // the icon for the activity display
  instrument: {                                             // the PC or notebook used
    description: '${PCDescription}',
    name: '${PCName}'
  },
  object: '${object}',                                      // the meta data of the thing that was worked on
  result: '${result}',                                      // result of the activity
  startTime: '${startTime}'                                 // when the activity has been started
}
```

### Data Types

#### Activity Status

    'CompletedActionStatus',                                  // action was successfull
    'FailedActionStatus'                                      // action was not successfull

#### Activity Types

    'ControlAction',                                          // startup/shutdown activity
    'AddAction',                                              // create documents
    'DeleteAction',                                           // remove documents
    'ReplaceAction',                                          // update documents
    'SendAction',                                             // export documents / replicate to action
    'ReceiveAction',                                          // import documents / replicate from action
    'SearchAction'                                            // search for documents

#### Book Format Types

    'Paperback',
    'Hardcover',
    'EBook'

#### Date

Date value in the format [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) like this:

    **Date**:	                         2015-11-04
    **Combined date and time in UTC**:	 2015-11-04T09:20:22+00:00
                                         2015-11-04T09:20:22Z
                                         20151104T092022Z
    **Week**:	                         2015-W45
    **Date with week number**:	         2015-W45-3
    **Ordinal date**:	                 2015-308

#### ImageObject

```javascript
{
  @context: 'http://schema.org',
  @type: 'ImageObject',  
  caption: 'string',
  contentUrl: URL                      // could be embedded base64 encoded
  encodingFormat: 'string'             // mime type  
}  
```

#### Organization

```javascript
{
  @context: 'http://schema.org',
  @type: 'Organization',
  description: 'string',
  email: 'string',
  legalName: 'string',
  logo: ImageObject,
  name: 'string'
}
```

#### Person

```javascript
{
  @context: 'http://schema.org',
  @type: 'Person',
  description: 'string',  
  email: 'string',
  familyName: 'string',
  givenName: 'string',
  honorificPrefix: 'string',          // Dr./Mrs./Mr.
  honorificSuffix: 'string',          // M.D./PhD/MSCSW
  jobTitle: 'string',
  name: 'string'
}
```

#### URL

Text in format:

    protocol://subdomain.domain