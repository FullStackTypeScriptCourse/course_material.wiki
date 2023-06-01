# Mongoose code
## Transform Document
Mongoose gives us 2 methods to transform a MongoDB Document to either 1: js POJO or 2: JSON
See [documentation here](https://mongoosejs.com/docs/api/document.html#Document.prototype.toJSON())

```js
'use strict';
const mongoose = require('mongoose');

let UserSchema = new mongoose.Schema({
    name: String
});

let PostSchema = new mongoose.Schema({
  title: String,
  postedBy: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
  },
  comments: [{
    text: String,
    postedBy: {
      type: mongoose.Schema.Types.ObjectId,
      ref: 'User'
    }
  }]

}, {
  toObject: {
    transform: function (doc, ret) {
      delete ret._id;
    }
  },
  toJSON: {
    transform: function (doc, ret) {
      delete ret._id;
    }
  }
});

module.exports = mongoose.model("User", UserSchema);
module.exports = mongoose.model("Post", PostSchema);
```
`doc` is referring to the mongo document, while `ret` refers to the transformed result.
`toJSON` is used when doing this: `JSON.stringify(doc)`
`toObject` is used when doing this: `doc.toObject();`

## Validation
Unique validation is a more complex validation (than e.g just checking if a property is a string) since it requires mongodb to look for an index. There is a [tool](https://www.npmjs.com/package/mongoose-unique-validator) that helps.
```ts
import uniqueValidator from "mongoose-unique-validator";
...
const mySchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    unique: true,
  },
  ...
});
mySchema.plugin(uniqueValidator);
```
This will do the unique constraint validation and give os a wellformed json error response with the cause of the problem rather than a mongodb E11000 error.