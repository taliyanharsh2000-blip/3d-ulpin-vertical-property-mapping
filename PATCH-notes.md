# Changes to your EXISTING backend files

## 1. models/Property.js - add these fields to the schema
```js
ownerPhoto: { filename: String, mimetype: String, uploadedAt: { type: Date, default: Date.now } },
verification: {
  status: { type: String, enum: ['pending', 'verified', 'rejected'], default: 'pending' },
  note: String,
  by: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  at: Date
},
```

## 2. routes/properties.js - the POST (register) route
```js
const { upload, parseJsonFields, requirePhoto, uploadErrors } = require('../middleware/upload');

router.post('/', auth, upload.single('photo'), uploadErrors, requirePhoto,
  parseJsonFields('coordinates', 'parcelGeometry', 'units'), async (req, res) => {
    // existing create logic, plus:
    // ownerPhoto: { filename: req.file.filename, mimetype: req.file.mimetype }
  });
```

## 3. server.js
```js
app.use('/api', require('./routes/profile'));
// Do NOT add express.static for backend/uploads - photos stay private.
```

## 4. package.json

Run `npm i multer`.
