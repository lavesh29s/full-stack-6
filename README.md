require('dotenv').config();
const express = require('express');
const mongoose = require('mongoose');
const bodyParser = require('body-parser');
const cors = require('cors');

const app = express();
app.use(cors());
app.use(bodyParser.json());

// 1. MongoDB connection
mongoose.connect(process.env.MONGODB_URI || 'mongodb://localhost:27017/bank', {
  useNewUrlParser: true,
  useUnifiedTopology: true
}).then(() => {
  console.log('MongoDB connected');
}).catch(err => {
  console.error('MongoDB connection error:', err);
});

// 2. Account schema
const accountSchema = new mongoose.Schema({
  accountId: { type: String, unique: true },
  balance: { type: Number, default: 0 }
});
const Account = mongoose.model('Account', accountSchema);

// 3. Money transfer endpoint
app.post('/api/transfer', async (req, res) => {
  try {
    const { fromId, toId, amount } = req.body;
    if (!fromId || !toId || typeof amount !== 'number' || amount <= 0) {
      return res.status(400).json({ message: 'Invalid request params' });
    }
    if (fromId === toId) {
      return res.status(400).json({ message: 'Cannot transfer to same account' });
    }

    // Fetch accounts
    const [fromAcc, toAcc] = await Promise.all([
      Account.findOne({ accountId: fromId }),
      Account.findOne({ accountId: toId })
    ]);

    if (!fromAcc || !toAcc) {
      return res.status(404).json({ message: 'Account not found' });
    }

    // 4. Check sufficient funds in “from” account
    if (fromAcc.balance < amount) {
      return res.status(400).json({ message: 'Insufficient funds' });
    }

    // 5. Deduct from sender using atomic update check
    const updateFrom = await Account.updateOne(
      { accountId: fromId, balance: { $gte: amount } },
      { $inc: { balance: -amount } }
    );
    if (updateFrom.modifiedCount === 0) {
      return res.status(409).json({ message: 'Concurrent update conflict – retry' });
    }

    // 6. Credit receiver
    const updateTo = await Account.updateOne(
      { accountId: toId },
      { $inc: { balance: amount } }
    );
    if (updateTo.modifiedCount === 0) {
      // Rollback the deduction
      await Account.updateOne({ accountId: fromId }, { $inc: { balance: amount } });
      return res.status(500).json({ message: 'Failed to credit recipient – rollback performed' });
    }

    return res.json({ message: `Transferred ${amount} from ${fromId} to ${toId}` });

  } catch (err) {
    console.error('Transfer error:', err);
    res.status(500).json({ message: 'Internal server error' });
  }
});

// 4. (Optional) Endpoint for creating accounts
app.post('/api/account', async (req, res) => {
  try {
    const { accountId, balance = 0 } = req.body;
    if (!accountId) {
      return res.status(400).json({ message: 'accountId required' });
    }
    const acc = new Account({ accountId, balance });
    await acc.save();
    return res.json({ message: 'Account created', account: acc });
  } catch (err) {
    if (err.code === 11000) {
      return res.status(409).json({ message: 'accountId already exists' });
    }
    console.error(err);
    return res.status(500).json({ message: 'Internal server error' });
  }
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
