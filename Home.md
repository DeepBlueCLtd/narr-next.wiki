## Data model

Our database is an array of structured diary entries.  Each diary entry shares these fields:
````
{
    id: GUID,
    created: Date,
    type: String,
    privacy: String (enum)
}
````

Different types of entry then have additional fields, such as course-change:
````
{
    ...
    course: Number,
    speed: Number,
    reason: String
}
````