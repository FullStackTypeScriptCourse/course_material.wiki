# Mongoose code
...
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