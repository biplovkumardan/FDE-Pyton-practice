# MongoDB CRUD Commands (Mongosh)

The examples use the `FDE` database and its `students` collection, as shown in
MongoDB Compass. The documents in the screenshot have the fields `name`,
`age`, and `course`:

| Name | Age | Course |
| --- | ---: | --- |
| Veera | 27 | Python |
| Ravi | 25 | AWS |
| Kiran | 28 | DevOps |
| BKD | 22 | FDE-Database-mongo |

Run these commands in a connected `mongosh` shell.

## Select the database

```javascript
use("FDE")
```

MongoDB creates the database and collection when data is first inserted. If
you want to create the collection explicitly, do so only if it does not
already exist:

```javascript
db.createCollection("students")
```

## Create: insert documents

The four screenshot documents already exist, so do not insert them again.
This example adds a separate document with the same field structure:

```javascript
db.students.insertOne({
  name: "CRUD Example",
  age: 24,
  course: "MongoDB"
})
```

Insert multiple new documents:

```javascript
db.students.insertMany([
  { name: "Bulk Example 1", age: 21, course: "Python" },
  { name: "Bulk Example 2", age: 23, course: "AWS" }
])
```

MongoDB automatically adds a unique `_id` field to each inserted document.
Run insert examples only when you intend to add those documents.

## Read: find documents

Find all students:

```javascript
db.students.find()
```

Find one of the screenshot documents by name:

```javascript
db.students.findOne({ name: "Veera" })
```

Find students taking Python:

```javascript
db.students.find({ course: "Python" })
```

Find students age 25 or older:

```javascript
db.students.find({ age: { $gte: 25 } })
```

Return selected fields and omit MongoDB's `_id` field:

```javascript
db.students.find(
  { course: "AWS" },
  { _id: 0, name: 1, age: 1, course: 1 }
)
```

Sort by age from highest to lowest and return at most five documents:

```javascript
db.students.find().sort({ age: -1 }).limit(5)
```

Count students taking MongoDB:

```javascript
db.students.countDocuments({ course: "MongoDB" })
```

## Update: modify documents

Change the example document's age and course:

```javascript
db.students.updateOne(
  { name: "CRUD Example" },
  { $set: { age: 25, course: "MongoDB Basics" } }
)
```

Increment the age of matching example documents by one:

```javascript
db.students.updateMany(
  { name: "CRUD Example" },
  { $inc: { age: 1 } }
)
```

`updateOne` changes the first matching document; `updateMany` changes all
matching documents. Use a specific filter: an empty filter `{}` can match
every document in the collection.

## Delete: remove documents

Inspect the example document before deleting it:

```javascript
db.students.find({ name: "CRUD Example" })
```

Delete one matching example document:

```javascript
db.students.deleteOne({ name: "CRUD Example" })
```

Delete all documents matching a filter (for example, clean up the bulk
examples after checking them):

```javascript
db.students.find({ name: { $in: ["Bulk Example 1", "Bulk Example 2"] } })
db.students.deleteMany({
  name: { $in: ["Bulk Example 1", "Bulk Example 2"] }
})
```

`deleteMany({})` removes every document in `students`. Use it only when you
intentionally want to empty the collection; it does not drop the collection.