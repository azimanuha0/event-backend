// routes/events.js
const express = require('express');
const router = express.Router();

// temporary test route (no DB yet)
router.get('/', (req, res) => {
  res.json({ message: 'Events route is working!' });
});

module.exports = router;
